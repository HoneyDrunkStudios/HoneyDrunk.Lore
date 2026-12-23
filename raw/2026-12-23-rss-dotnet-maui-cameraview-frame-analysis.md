---
source: "https://devblogs.microsoft.com/dotnet/whats-new-in-cameraview-v9/"
title: "QR scanning, photo effects, and live filters in CameraView v9"
author: "Shaun Lawrence"
date_published: "2026-12-21"
date_clipped: "2026-12-23"
category: ".NET Ecosystem"
source_type: "rss"
---

# QR scanning, photo effects, and live filters in CameraView v9

> This is a guest post from Shaun Lawrence, a Microsoft MVP, speaker, and published author. He is a maintainer of the .NET MAUI Community Toolkit, Xamarin Community Toolkit, and Orbit game engine.

[CameraView](https://learn.microsoft.com/dotnet/communitytoolkit/maui/views/camera-view) in the .NET MAUI Community Toolkit manages the camera session, shows a live preview, and captures photos and video. [Version 9.0.0 of `CommunityToolkit.Maui.Camera`](https://github.com/CommunityToolkit/Maui/releases/tag/9.0.0-camera) gives your app three places to add its own code to that workflow.

| `CameraView` property | When your code runs | What you can do with it |
| --- | --- | --- |
| `Scenario` | During the live camera session | Read frames in shared C# or attach to a native camera pipeline |
| `PhotoEffect` | After a still capture, before the app receives it | Resize the image or add a watermark |
| `PreviewEffect` | While the viewfinder draws | Change the live view without changing what the camera captures |

In this post, we’ll use **Stocktake**, a sample .NET MAUI app, to see how these CameraView APIs fit into a stocktaking workflow. The scanner uses a scenario to read a stock label. After confirming the item, the user enters the count and can open a photo camera to document damage. The photo camera uses a still-image effect to resize the attachment and a preview effect to change the viewfinder. The app saves counts and attachments on the device.

## Use CameraView v9 in your app

Camera v9 requires `Microsoft.Maui.Controls` 11.0.10 or later. If your .NET 11 template project still resolves `$(MauiVersion)` to 11.0.0, NuGet restore fails with `NU1605` because the app pins an older version than the camera package requires. Update your existing Controls reference or central package version before restoring. The following project references show the minimum versions.

```xml
<PackageReference Include="Microsoft.Maui.Controls" Version="11.0.10" />
<PackageReference Include="CommunityToolkit.Maui.Camera" Version="9.0.0" />
```

Register the camera package on your existing builder in `MauiProgram.cs`.

```csharp
using CommunityToolkit.Maui;

// In CreateMauiApp, before builder.Build():
builder.UseMauiCommunityToolkitCamera();
```

Declare the camera permissions for each target platform and request access where required before showing the view. If you are upgrading from an earlier camera release, review the full notes for dependency and behavior changes, including breaking changes. [CameraView setup and permissions](https://learn.microsoft.com/dotnet/communitytoolkit/maui/views/camera-view#platform-specific-initialization) · [Full Camera v9.0.0 release notes and breaking changes](https://github.com/CommunityToolkit/Maui/releases/tag/9.0.0-camera#updates-bug-fixes-and-breaking-changes-by-feature)

## What is a camera scenario?

A camera scenario extends the live camera session managed by `CameraView`. Assign one scenario to `CameraView.Scenario` before starting the preview. The Toolkit attaches it for the lifetime of the session. If you assign a different scenario while the preview is running, the new one takes effect when the next session starts.

The Toolkit offers two ways to extend the session. `FrameAnalysisCameraScenario` delivers pixels to a shared C# callback. `PlatformCameraScenario` gives you hooks to attach to the native camera pipeline on each platform.

![Two camera scenario types: shared C# frame analysis and native hooks for Android, iOS, Mac Catalyst, and Windows.](https://devblogs.microsoft.com/dotnet/wp-content/uploads/sites/10/2026/12/cameraview-scenarios.webp)

### FrameAnalysisCameraScenario exposes pixels to shared C#

The Toolkit delivers live frames through `AnalyzeFrame(CameraFrame)` in a common pixel format. It reads those frames from Android’s Jetpack CameraX library, an AVFoundation video-data output on iOS and Mac Catalyst, and a media frame reader on Windows. Use the default `Gray8` format for luminance or `Bgra8888` if the analyzer needs color.

The callback runs on a background thread and receives one frame at a time. The Toolkit can skip frames while analysis is busy. Each frame is borrowed for the duration of the callback, so copy any pixels you need afterward. Frame analysis pauses during video recording on Android and iOS 15. [Camera scenarios and frame analysis](https://github.com/CommunityToolkit/Maui/pull/3274)

#### How Stocktake reads QR codes in shared C#

In **Shared C# · ZXing.Net** mode, Stocktake uses `Gray8` because the decoder only needs luminance. The scanner in [`SharedQrCodeScenario.cs`](https://github.com/bijington/Stocktake/blob/main/StocktakeSample/SharedQrCodeScenario.cs) copies the pixel rows into a reusable buffer and limits ZXing to QR codes. The page supplies `MainThread.BeginInvokeOnMainThread` as the dispatcher so the scanner can send the decoded string back to the UI. A session check discards any result queued before the preview stopped or restarted.

```csharp
public override void AnalyzeFrame(CameraFrame frame)
{
    var session = Volatile.Read(ref activeSession);
    if (session is null)
    {
        return;
    }

    var pixelCount = checked(frame.Width * frame.Height);
    if (session.Pixels.Length != pixelCount)
    {
        session.Pixels = new byte[pixelCount];
    }

    frame.CopyPixelsTo(session.Pixels, CameraFrameFormat.Gray8);
    var source = new PlanarYUVLuminanceSource(
        session.Pixels, frame.Width, frame.Height,
        0, 0, frame.Width, frame.Height, false);

    var code = session.Decoder.Decode(source)?.Text;
    if (code is null || code == session.LastCode)
    {
        return;
    }

    session.LastCode = code;
    dispatch(() =>
    {
        if (ReferenceEquals(session, Volatile.Read(ref activeSession)))
        {
            reportCode(code);
        }
    });
}
```

The decoded value reaches `AcceptCode` on the page. This is where scanning becomes stocktaking: the app finds a matching stock keeping unit (SKU) and opens a confirmation before navigating to the count page. It shows a message for a code outside the catalog. This sample uses an `async void` handler because the scanner delivers results through an `Action<string>` callback. The page handles confirmation and navigation errors in `ConfirmItemAsync`.

```csharp
async void AcceptCode(string value)
{
    if (!scanning || !loaded || confirming || suspended)
    {
        return;
    }

    var sku = value.Trim();
    var item = StockStore.Catalog.FirstOrDefault(item => item.Sku.Equals(sku, StringComparison.OrdinalIgnoreCase));
    if (item is not null)
    {
        await ConfirmItemAsync(item);
    }
    else
    {
        cameraStatus.Text = "That QR code does not match a stock item.";
    }
}
```

### PlatformCameraScenario plugs into the native camera session

Assign a `PlatformCameraScenario` to `CameraView.Scenario` when your app needs to work with the camera session through native APIs. The Toolkit provides a `PlatformCameraSession` to the hook for the current platform. Your scenario uses that hook to add an output or start processing frames.

| Platform | Hook | What you can attach |
| --- | --- | --- |
| Android | `CreateUseCase` | A CameraX use case such as `ImageAnalysis` |
| iOS and Mac Catalyst | `CreateCaptureOutput` | An AVFoundation output such as `AVCaptureMetadataOutput` |
| Windows | `AttachToMediaCapture` | A disposable attachment such as a media frame reader registration |

On Android, iOS, and Mac Catalyst, the Toolkit calls `OnAttached` after it binds the use case or adds the capture output. Release the resources you created in `OnDetached`, which can also run if binding fails before `OnAttached`. On Windows, the object returned by `AttachToMediaCapture` owns cleanup for the reader. If a scenario fails, the Toolkit reports a `CameraScenarioException` through `ErrorOccurred`. The platform guide includes examples using ML Kit on Android and a media frame reader on Windows. [Platform barcode scanning guide](https://learn.microsoft.com/dotnet/communitytoolkit/maui/scenarios/platform-barcode-scanning)

#### Android with CameraX

On Android, override `CreateUseCase` to return a CameraX `ImageAnalysis` use case. The Toolkit binds it alongside the preview. Use the session’s analysis executor to run the decoder, and set `StrategyKeepOnlyLatest` so decoding can skip older frames when the scanner is busy. Add these members to an Android-specific `PlatformCameraScenario` subclass. They use `AndroidX.Camera.Core` and `Java.Util.Concurrent`. The constructor supplies `onCode`, and `QrAnalyzer` implements `ImageAnalysis.IAnalyzer`.

```csharp
ImageAnalysis? analysis;
QrAnalyzer? analyzer;
IExecutor? executor;

protected override UseCase CreateUseCase(PlatformCameraSession session)
{
    using var builder = new ImageAnalysis.Builder();
    builder.SetBackpressureStrategy(ImageAnalysis.StrategyKeepOnlyLatest);
    var useCase = builder.Build()
        ?? throw new InvalidOperationException("CameraX could not create image analysis.");

    analysis = useCase;
    executor = session.AnalysisExecutor;
    return useCase;
}

protected override void OnAttached()
{
    if (analysis is { } useCase && executor is { } backgroundExecutor)
    {
        analyzer = new QrAnalyzer(onCode);
        useCase.SetAnalyzer(backgroundExecutor, analyzer);
    }
}

protected override void OnDetached()
{
    if (analyzer is { } oldAnalyzer && executor is { } backgroundExecutor)
    {
        oldAnalyzer.Stop();
        analysis?.ClearAnalyzer();
        backgroundExecutor.Execute(new Java.Lang.Runnable(oldAnalyzer.Dispose));
    }

    analysis?.Dispose();
    analysis = null;
    analyzer = null;
    executor = null;
}
```

In `QrAnalyzer.Analyze`, read the Y plane for a luminance-based QR decoder such as ZXing.Net, accounting for row stride when copying pixels. Post the decoded text to the UI thread and close every `IImageProxy` in `finally` so CameraX can deliver another frame. The Toolkit’s complete Android example uses ML Kit. [Android scenario](https://github.com/CommunityToolkit/Maui/blob/15b2273b600678ed6d5b699e1b7e8b8228a8060e/samples/CommunityToolkit.Maui.Sample/Platforms/Android/PlatformBarcodeScanningScenario.cs) · [ML Kit analyzer](https://github.com/CommunityToolkit/Maui/blob/15b2273b600678ed6d5b699e1b7e8b8228a8060e/samples/CommunityToolkit.Maui.Sample/Platforms/Android/BarcodeAnalyzer.cs)

#### iOS and Mac Catalyst with AVFoundation

Stocktake offers AVFoundation QR scanning on iOS and Mac Catalyst alongside its shared ZXing.Net scanner. Both send the decoded SKU to `AcceptCode` for the same item lookup and confirmation. Stocktake restarts the preview when you change the scanner mode or select **Scan next item**, which also lets you scan the same SKU again.

Select **Native · AVFoundation** in the scanner picker, start the scanner if needed, and point it at **BIN-101** again. The app shows the same confirmation using the native result. Here is how `StocktakePage` selects the scenario before the session starts.

```csharp
#if IOS || MACCATALYST
camera.Scenario = UseNativeScanner
    ? new QrCodeScenario(AcceptCode)
    : new SharedQrCodeScenario(AcceptCode, MainThread.BeginInvokeOnMainThread);
#else
camera.Scenario = new SharedQrCodeScenario(AcceptCode, MainThread.BeginInvokeOnMainThread);
#endif
```

In `QrCodeScenario.cs`, `CreateCaptureOutput` gives the Toolkit an `AVCaptureMetadataOutput`. Once the output has joined the session, `OnAttached` checks whether the camera supports QR detection and registers a delegate on the main queue. The delegate passes decoded QR text to the page. [Native scenario implementation](https://github.com/bijington/Stocktake/blob/main/StocktakeSample/QrCodeScenario.cs)

```csharp
protected override AVCaptureOutput CreateCaptureOutput(PlatformCameraSession session)
{
    output = new AVCaptureMetadataOutput();
    return output;
}

protected override void OnAttached()
{
    if (output is not { } metadataOutput)
    {
        return;
    }

    if ((metadataOutput.AvailableMetadataObjectTypes & AVMetadataObjectType.QRCode) == 0)
    {
        throw new InvalidOperationException("This camera cannot read QR codes.");
    }

    receiver = new QrCodeDelegate(onCode);
    metadataOutput.SetDelegate(receiver, DispatchQueue.MainQueue);
    metadataOutput.MetadataObjectTypes = AVMetadataObjectType.QRCode;
}
```

In `OnDetached`, Stocktake clears the delegate from the output, then disposes the output and delegate it created.

```csharp
protected override void OnDetached()
{
    output?.SetDelegate(null, null);
    output?.Dispose();
    output = null;

    receiver?.Dispose();
    receiver = null;
}
```

#### Windows with MediaFrameReader

On Windows, override `AttachToMediaCapture` to start a `MediaFrameReader` on the camera session the Toolkit already opened. Request CPU-backed frames if your decoder reads a `SoftwareBitmap`. These members belong in a Windows-specific `PlatformCameraScenario` subclass with imports for `Windows.Media.Capture`, `Windows.Media.Capture.Frames`, and `Windows.Media.MediaProperties`. The constructor supplies `onCode`. The reader requests BGRA8, and the returned `QrFrameSubscription` owns the reader.

```csharp
protected override MediaCaptureMemoryPreference MemoryPreference =>
    MediaCaptureMemoryPreference.Cpu;

protected override async Task<IDisposable?> AttachToMediaCapture(
    PlatformCameraSession session, CancellationToken token)
{
    token.ThrowIfCancellationRequested();
    var capture = session.MediaCapture;
    var source = session.PreviewFrameSource
        ?? capture.FrameSources.Values.FirstOrDefault(
            frameSource => frameSource.Info.SourceKind == MediaFrameSourceKind.Color)
        ?? throw new InvalidOperationException("The camera has no colour frame source.");

    var reader = await capture.CreateFrameReaderAsync(source, MediaEncodingSubtypes.Bgra8);
    try
    {
        token.ThrowIfCancellationRequested();
        reader.AcquisitionMode = MediaFrameReaderAcquisitionMode.Realtime;
        var status = await reader.StartAsync();
        token.ThrowIfCancellationRequested();
        if (status != MediaFrameReaderStartStatus.Success)
        {
            throw new InvalidOperationException($"The QR frame reader could not start ({status}).");
        }

        return new QrFrameSubscription(reader, onCode);
    }
    catch
    {
        reader.Dispose();
        throw;
    }
}
```

In `QrFrameSubscription`, subscribe to `FrameArrived` and use `TryAcquireLatestFrame` to get the newest frame. Pass its pixels to a decoder such as ZXing.Net, then dispose the frame and bitmap. The Toolkit disposes the returned subscription when the session ends. The subscription unsubscribes from `FrameArrived` and disposes the reader. The Toolkit owns the underlying `MediaCapture`. If startup fails or cancellation is observed after a native call completes, the override disposes the reader before handing ownership to the subscription. [Complete Windows scenario](https://github.com/CommunityToolkit/Maui/blob/15b2273b600678ed6d5b699e1b7e8b8228a8060e/samples/CommunityToolkit.Maui.Sample/Platforms/Windows/PlatformBarcodeScanningScenario.cs)

## PhotoEffect resizes a damage photo after capture

A `CameraPhotoEffect` receives the encoded image on a background thread after the shutter fires and before your app receives the photo. It runs once per still capture and returns a readable stream positioned at the beginning. The Toolkit owns the input stream. Stocktake uses SkiaSharp to resize upright images that exceed 1,024 pixels on their longest side. Small images and images with a non-default EXIF orientation retain their original bytes. EXIF orientation is metadata that tells an image viewer how to rotate or mirror the pixels. The sample skips those images to preserve their display orientation. [ResizePhotoEffect implementation](https://github.com/bijington/Stocktake/blob/main/StocktakeSample/ResizePhotoEffect.cs)

```csharp
using CommunityToolkit.Maui.Core;
using SkiaSharp;

sealed class ResizePhotoEffect(int maximumSide) : CameraPhotoEffect
{
    public override async ValueTask<Stream> ApplyPhotoEffect(
        CameraPhoto photo, CancellationToken token = default)
    {
        ArgumentOutOfRangeException.ThrowIfNegativeOrZero(maximumSide);

        using var input = new MemoryStream();
        await photo.Stream.CopyToAsync(input, token);

        using var data = SKData.CreateCopy(input.ToArray());
        using var codec = SKCodec.Create(data)
            ?? throw new InvalidDataException("Unable to read the captured JPEG.");

        var info = codec.Info;
        var longestSide = Math.Max(info.Width, info.Height);
        if (longestSide <= maximumSide || codec.EncodedOrigin != SKEncodedOrigin.TopLeft)
        {
            return new MemoryStream(input.ToArray(), writable: false);
        }

        token.ThrowIfCancellationRequested();
        using var bitmap = SKBitmap.Decode(codec)
            ?? throw new InvalidDataException("Unable to decode the captured JPEG.");

        var scale = (double)maximumSide / longestSide;
        var size = new SKSizeI(
            Math.Max(1, (int)Math.Round(info.Width * scale)),
            Math.Max(1, (int)Math.Round(info.Height * scale)));

        using var resized = bitmap.Resize(size, new SKSamplingOptions(SKFilterMode.Linear))
            ?? throw new InvalidOperationException("Unable to resize the captured JPEG.");
        using var jpeg = resized.Encode(SKEncodedImageFormat.Jpeg, 85)
            ?? throw new InvalidOperationException("Unable to encode the resized JPEG.");

        token.ThrowIfCancellationRequested();
        return new MemoryStream(jpeg.ToArray(), writable: false);
    }
}
```

The count page configures the effect when it creates the photo camera.

```csharp
readonly CameraView camera = new() { PhotoEffect = new ResizePhotoEffect(1024) };
```

The capture below uses the active camera session’s cancellation token so stopping the camera cancels the pending capture. When you select **Take damage photo**, `CaptureImage` returns the stream after the effect has run. The page holds those bytes until you select **Save count**, which stores the photo and damage status with the selected SKU. Try an upright capture larger than 1,024 pixels to see the resize path. The preview and video are unaffected. If the effect throws, the Toolkit reports `MediaCaptureFailed` and the direct capture call throws a `CameraException`. [Photo effect release notes](https://github.com/CommunityToolkit/Maui/releases/tag/9.0.0-camera)

```csharp
if (cameraSession is not { } session)
{
    return;
}

using var timeout = CancellationTokenSource.CreateLinkedTokenSource(session.Token);
timeout.CancelAfter(TimeSpan.FromSeconds(15));

using var captured = await camera.CaptureImage(timeout.Token);
using var buffer = new MemoryStream();
await captured.CopyToAsync(buffer, timeout.Token);
timeout.Token.ThrowIfCancellationRequested();
pendingPhoto = buffer.ToArray();
```

## PreviewEffect changes the viewfinder

A `CameraPreviewEffect` changes how the live camera image is drawn. It supplies an Android `RenderEffect` on Android 12 and later or transforms a Core Image frame on iOS and Mac Catalyst. Stocktake uses a saturation slider to demonstrate the effect. On Windows and older Android versions, Stocktake keeps the regular viewfinder and hides the slider. [SaturationPreviewEffect implementation](https://github.com/bijington/Stocktake/blob/main/StocktakeSample/SaturationPreviewEffect.cs)

Derive from `CameraPreviewEffect` and override `CreateRenderEffect` for Android or `ApplyPreviewEffect` for iOS and Mac Catalyst. The sample guards the class by platform and marks the Android implementation as requiring API 31.

```csharp
#if ANDROID || IOS || MACCATALYST
using CommunityToolkit.Maui.Core;
#if ANDROID
using System.Runtime.Versioning;
using Android.Graphics;
#else
using CoreImage;
#endif

#if ANDROID
[SupportedOSPlatform("android31.0")]
#endif
sealed class SaturationPreviewEffect : CameraPreviewEffect
{
    float saturation = 1f;

    public float Saturation
    {
        get => saturation;
        set
        {
            saturation = value;
            InvalidatePreviewEffect();
        }
    }

#if ANDROID
    protected override RenderEffect? CreateRenderEffect()
    {
        using var matrix = new ColorMatrix();
        matrix.SetSaturation(Saturation);
        using var filter = new ColorMatrixColorFilter(matrix);
        return RenderEffect.CreateColorFilterEffect(filter);
    }
#else
    public override CIImage? ApplyPreviewEffect(CIImage frame)
    {
        using var filter = new CIColorControls
        {
            InputImage = frame,
            Saturation = Saturation
        };
        return filter.OutputImage;
    }
#endif
}
#endif
```

Changing saturation updates the viewfinder without restarting the session. The effect’s property setter calls `InvalidatePreviewEffect()` so the viewfinder uses the new setting.

Slide to zero with the photo camera running and watch the camera image turn grayscale. **Take damage photo** still captures a color image through `PhotoEffect`. The preview effect only changes the viewfinder. If you want a saved photo to match a filter, apply the same setting in a photo effect. On iOS 15, preview effects pause during recording and can’t run alongside a native scenario that adds an `AVCaptureVideoDataOutput`. Stocktake’s native QR scanner uses `AVCaptureMetadataOutput`. [Preview effect release notes](https://github.com/CommunityToolkit/Maui/releases/tag/9.0.0-camera)

## Try all three features in Stocktake

Install the .NET 11 SDK and the .NET MAUI workload for your platform, then clone the Stocktake repository and open its `StocktakeSample` folder. The project already references `CommunityToolkit.Maui.Camera` 9.0.0 and .NET MAUI 11.0.10, registers the camera in `MauiProgram`, and declares the required camera permissions. [Sample source and setup](https://github.com/bijington/Stocktake#readme)

On a Mac with Xcode, run this from the sample folder. For Android, iOS, and Windows targets, follow the device and signing instructions in the sample README.

```sh
dotnet build StocktakeSample.csproj -t:Run -f net11.0-maccatalyst \
  -p:TrimMode=copy -p:Registrar=dynamic
```

Open these labels on another screen or print them. Each QR code contains the SKU shown below it.

| Storage bin | Packing tape | Work gloves |
| --- | --- | --- |
| QR code for BIN-101 | QR code for TAPE-204 | QR code for GLOVE-310 |
| BIN-101 · 12 expected | TAPE-204 · 24 expected | GLOVE-310 · 8 expected |

1. Select **Start camera** or **Scan next item** if you’ve already scanned a label. Grant access if prompted and aim at **BIN-101**. The confirmation shows **Storage bin**, **Aisle A · Shelf 1**, and **Expected 12**. Select **Count item**. If a camera is unavailable, choose the item with **Select an item manually**.

   ![Stocktake confirmation dialog for Storage bin, BIN-101, showing the shelf location and expected quantity of 12.](https://devblogs.microsoft.com/dotnet/wp-content/uploads/sites/10/2026/12/cameraview-scan-confirm.webp)
2. On the count page, enter **10** and select **Save count**. Stocktake returns to the scanner, reports **2 short**, and shows **1 of 3 items counted** on a fresh stocktake.
3. Select **Scan next item**, scan **TAPE-204**, and confirm it. Enter **24**, turn on **Item is damaged**, and select **Start photo camera**. Frame a box or another object, select **Take damage photo**, and then save. The app reports a matching count. To verify resizing, take an upright JPEG whose original long edge exceeds 1,024 pixels and whose EXIF orientation is normal. Create an `SKCodec` from the returned stream and check its `Info` property, or open the saved JPEG in an image inspector. Its longest edge should be 1,024 pixels. A smaller or EXIF-rotated input passes through unchanged.

   ![Packing tape count set to 24 with Item is damaged turned on and a red-striped box in the photo viewfinder.](https://devblogs.microsoft.com/dotnet/wp-content/uploads/sites/10/2026/12/cameraview-packing-tape.webp)
4. Select **Scan next item**, scan and confirm **GLOVE-310**, enter **8**, and turn on **Item is damaged**. Start the photo camera. If **Viewfinder saturation** is available, slide it to zero to turn the viewfinder grayscale. Then select **Take damage photo**. The saved photo retains its color. Save the count, then select **Scan next item** and scan the same label to check that the count, damage switch, and photo were restored.

   ![Work gloves in the grayscale viewfinder with Viewfinder saturation set to zero.](https://devblogs.microsoft.com/dotnet/wp-content/uploads/sites/10/2026/12/cameraview-grayscale.webp)

   ![The captured color photo of the work gloves on the count page, ready to save.](https://devblogs.microsoft.com/dotnet/wp-content/uploads/sites/10/2026/12/cameraview-captured.webp)

## Summary

The Stocktake application shows how `CameraView` can be extended to scan a QR code, resize a captured photo, and filter the live viewfinder. These examples are only scratching the surface of what is possible. You could run a model on the device to detect objects in live frames, check for blur before capture, or add a timestamp to a photo before saving it. A preview effect could boost contrast in the viewfinder while preserving the original image for capture. Choose the extension point based on when your app needs to do the work.

## Next steps

Run Stocktake to try the camera extensions together, then use the CameraView docs to add the extension your app needs. If you’re upgrading, check the breaking changes before deploying. Share questions and feedback in the Toolkit’s GitHub discussions. [Stocktake sample](https://github.com/bijington/Stocktake#readme) · [CameraView documentation](https://learn.microsoft.com/dotnet/communitytoolkit/maui/views/camera-view) · [Camera v9.0.0 release notes](https://github.com/CommunityToolkit/Maui/releases/tag/9.0.0-camera) · [Community Toolkit discussions](https://github.com/CommunityToolkit/Maui/discussions)
