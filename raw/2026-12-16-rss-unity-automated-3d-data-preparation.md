---
source: "https://unity.com/blog/automate-3d-data-prep-ai-agents-and-pipelines"
title: "Automate 3D data prep with AI agents and pipelines: Four workflows from Unity experts"
author: "Shanti Zachariah"
date_published: "2026-12-11"
date_clipped: "2026-12-16"
category: "Technical Art & Creator Tools"
source_type: "rss"
additional_categories: ["Workflow Automation"]
---

# Automate 3D data prep with AI agents and pipelines: Four workflows from Unity experts

*3D data preparation is the process of converting CAD, mesh, and point-cloud data into optimized, real-time-ready 3D assets that run smoothly on target devices, from web browsers to automotive HMI.*

*This article highlights the tips and example workflows from the webinar [Break the skills bottleneck: Make 3D data prep self-serve](https://unity.com/resources/self-serve-3d-data-prep-webinar). The webinar was presented by Unity’s Jerome Maurey-Delaunay and Simon Nagel, both staff solutions architects, and Matthew Sutton, senior manager, software development consultant.*

Real-time 3D can empower smarter decisions that [accelerate time to market](https://unity.com/vn/resources/obayashi), [optimize efficiency, lower costs](https://unity.com/resources/nmy-scaling-xr-aviation-training-for-lufthansa-group), and [put your products in front of more people](https://unity.com/resources/camille-fournet), on any device.

But data preparation for real-time applications is often a resource-intensive task, requiring scarce, specialized skills to optimize data into correct formats for specific devices and use cases.

To help teams speed up their development, without relying on specialists, Unity provides AI-first tools like [Unity CLI and the Pipeline package](https://unity.com/the-unity-cli-1.0-is-here), and the experimental, open source [Unity Industry AI Workflows](https://github.com/Unity-Technologies/industry-ai-workflows) GitHub repository. This repo provides tailored MCP plugins for [Unity Asset Manager](https://unity.com/products/asset-manager), [Unity Asset Transformer](https://unity.com/products/unity-asset-transformer), and [Pipeline Automation](https://unity.com/blog/automating-3d-production-pipelines-with-unity) – Industry-specific tools that can run on a customer’s own infrastructure.

Use these tools, together with your preferred AI agents, to get a productivity-boosting workaround to the 3D data prep skills bottleneck.

An example of setting up an automated pipeline in the Unity Cloud Dashboard

## Key takeaways

- Unity provides AI-first tools such as:
  - [Unity CLI](https://unity.com/the-unity-cli-1.0-is-here), a standalone command-line tool for installing and managing Unity Editors and modules from a terminal. Use Unity CLI together with the [Unity Pipeline package](https://docs.unity.com/en-us/unity-cli/unity-pipeline/unity-pipeline-package) to drive a running Editor on your machine, so a script or an agent could open a project, run a command and check the result.
  - [Experimental MCP (Model Context Protocol) plugins](https://github.com/Unity-Technologies/industry-ai-workflows) for Unity Asset Manager (central asset repository), Asset Transformer (CAD, mesh, and point-cloud to real-time-ready 3D) and Pipeline Automation (trigger and monitor conversion pipelines). These plugins give your agents the tailored skills to automate 3D data prep with these three Industry-specific toolsets (that can run on a customer’s own infrastructure).
- In this post, Unity Staff Solution Architects demonstrate four model-agnostic workflows in action that show how to combine AI-led and human-controlled workflows to dramatically reduce production time:
  - A product configurator built from three chair assets and two prompts, including JT-to-FBX conversion and material mapping
  - A CAD model converted into four LOD variants, from print to HMI, for multiplatform deployment
  - A legacy OpenFlight library converter built in under 12 active hours that outputs GLB and USDZ files, and pushes them to Asset Manager
  - A paper sketch turned into a reusable cloud pipeline
- Keep three principles in mind to govern your AI-led data prep:
  - A human always stays in control, with interfaces to review and take over at any point.
  - Spend tokens wisely: Use AI for tasks that need intelligence and pipelines for repetition.
  - Aim for predictable, reliable outcomes by defining processes in a pipeline rather than only in a prompt.

## Go faster with Unity Industry AI-led tools and workflows

An agent can use Unity CLI and the Pipeline package to control the Editor in the same project, scene, and moment. You can see the changes and progress live and take over with one click.

Additionally, to help you automate your workflows with Unity Industry-specific tools, you can use the [Unity Industry AI Workflows GitHub repo](https://github.com/Unity-Technologies/industry-ai-workflows). The repository was developed by [Matthew Sutton](https://uk.linkedin.com/in/matthew-sutton-66164a162), a senior manager, software development consultant at Unity. It provides separately installable Model Context Protocol (MCP) plugins for the following tools:

- [Unity Asset Manager](https://unity.com/products/asset-manager): A centralized repository for all 3D assets across your organization; preserves metadata, version history, and lifecycle status so teams can always pull from a single approved source
  - Use the `uam-mcp` to manage Unity Cloud organizations, projects, asset collections and references with your AI agent.
- [Unity Asset Transformer](https://unity.com/products/unity-asset-transformer): Transforms heavy CAD, mesh, and point-cloud data into real-time-ready 3D assets for data optimization at scale
  - Use the `uat-mcp` to process CAD/3D scenes and export optimized outputs with your AI agent.
- [Unity Pipeline Automation](https://unity.com/blog/automating-3d-production-pipelines-with-unity): A Unity package that enables users to automatically convert and optimize a newly uploaded CAD file to a 3D asset according to the standards required by a specific project, without manual intervention
  - Use the `upa-mcp` to create, trigger, and monitor Unity automation pipelines and jobs with your AI agent.

Installing the MCP is quick. Tell your AI tool of choice where the repo is and it installs the MCP for you. The repo functions as a Claude Code plugin marketplace but the skills work with other agent tools that support MCP and skills, such as GitHub Copilot in Visual Studio Code.

**Note:** A “skill”, as defined by Anthropic’s documentation for Claude, is a package of reusable instructions, workflows, and resources that teach an AI agent how to complete specific tasks reliably.

The plugins are experimental and open source, so try them out and adapt them to your workflows. We recommend using them the way the examples below do, with you reviewing and steering your agent.

## Make a product configurator with three assets and two prompts

*Note that the following examples use workflows that are model-agnostic; you can replicate them with any agent that supports the open-standard MCP and skills.*

In many industrial organizations, the data is already available. You might have 3D assets that exist in JT or other formats, along with material libraries, textures, shaders, and reference images.

In the webinar, Unity Staff Solution Architect [Simon Nagel](https://de.linkedin.com/in/simonnagelvr) shows the steps for building a simple product configurator from three chair assets in Unity Asset Manager, a material library, and a refere

![Prompting a product configurator in Unity](https://mip.web.unity.com/img/dcbPeAImJj09Vx4PNc8kMQfnpSG4bhXbI_IivVWcCZY/w:1999/h:981/q:75/f:avif/aHR0cHM6Ly9jZG4uc2FuaXR5LmlvL2ltYWdlcy9mdXZiampscC9wcm9kdWN0aW9uLzUyYWRkYmZiNTIyNjJlM2I2NjYyYjAzZWU5MzljN2Y0OGRhNzlmMmItMTk5OXg5ODEuanBn.avif)

Prompting a product configurator in Unity

To start, the agent brings in the data from Unity Asset Manager. The JT format is not supported by Asset Manager, so the agent triggers a conversion process with Asset Transformer and Pipeline Automation and brings the updated FBX version back into Asset Manager.

The agent adjusts material mapping for the new asset. A material assignment is taken from a reference model, also in the Asset Manager. A lookup table is created to make the correct material assignment and UVs are scaled by a factor of 7.

The agent writes readable scene logic for the chairs, environment, and lighting. The first render looks too basic, so the agent iterates against the reference images by adjusting exposure, adding a reflection probe, and darkening materials. It also hides bolts on the chair that don’t need to be rendered.

The resulting configurator has selectable chairs, material switching, an orbit camera, and a user interface.

AI creates a readable, working configurator, but the human user stays in control. They can decide if and how to fine tune the results in the Unity Editor, iterating with a mix of vibe coding and their own skills.

Watch the product configurator example [in the webinar](https://www.youtube.com/watch?v=TkX9B4-divg&t=786s).

## Convert a CAD model to a 3D asset with multiple LOD variants

In a second example workflow, Simon shows how non-programmers can prompt an agent to prepare and convert a CAD dataset to a 3D asset using the Asset Transformer SDK, without manual scripting.

![Prompting the AI agent to transform a CAD dataset with Asset Transformer SDK – no coding required](https://mip.web.unity.com/img/5JGzwkGu8DsbmvT55WrFkn80j18O7nR91HxKtI71OqM/w:1999/h:1125/q:75/f:avif/aHR0cHM6Ly9jZG4uc2FuaXR5LmlvL2ltYWdlcy9mdXZiampscC9wcm9kdWN0aW9uLzk4YTE0ZjYxM2VjNDAwMzI5NmYzYzBlYTQ5YTIzYmM2MDJhNTM1ZWUtMTk5OXgxMTI1LmpwZw.avif)

Prompting the AI agent to transform a CAD dataset with Asset Transformer SDK – no coding required

The agent accesses the data set, parses the master assembly, performs tessellation, and presents the results in a web-based frontend where a user can compare and refine the data. The web view includes options to rotate the model, show backfaces, change materials, and show the wireframe.

![The 3D asset in the web view](https://mip.web.unity.com/img/nhrYb7b80M_jlYy6D-qrBFuWO6V4kn2zsjOW_K3P9x8/w:1999/h:992/q:75/f:avif/aHR0cHM6Ly9jZG4uc2FuaXR5LmlvL2ltYWdlcy9mdXZiampscC9wcm9kdWN0aW9uLzUwZmFjMWY5ODFkN2ZkODZiNGFjNmYyODA4OTlhYmI0OGQ5NDA2OTUtMTk5OXg5OTIuanBn.avif)

The 3D asset in the web view

Next, the prompt tells the agent the goal of the upcoming session: To provide four versions of the same asset at different level-of-detail settings (LOD). This is a common request in industry: Create lightweight versions of an asset for multiple use cases that balance quality and performance.

- **LOD 0 for print quality**: The prompt for the agent was to produce a model with maximum polygon count quality (in this case, around 3.6 million triangles) suited for high-resolution 3D printing.
- **LOD 1 for real-time 3D applications**: The ask was for a model that can be used in interactive assembly visualization:
  - The agent sets center pivot points for rotating mechanical elements, such as the brake disc and moving brake calipers.
  - The agent creates an operational Unity project containing UI sliders to control brake movements and simulate deceleration.
- **LOD 2 for web-based viewing**: This version includes a polygon reduction from LOD1 to between 23,000–25,000 triangles:
  - The agent identifies and removes unseen internal geometry.
  - Small, complex hardware like bolts and bracket geometry is replaced with basic primitives like cylinders and cubes.
  - 3D holes are replaced with low-poly pentagonal caps or texture maps.
- **LOD 3 for in-car HMI on low-power chips**:
  - The polygon count is reduced to between 1,000–5,000 triangles by deleting back-face, non-visible geometry relative to camera perspectives.
  - The agent repairs broken mesh boundaries and simplifies complex shapes into low-poly proxy pipe geometries while preserving overall form factor.

This interactive optimization process can be captured as a script and embedded into repeatable automated cloud pipelines for future assets.

![The LOD 2 version of the asset for web-based viewing](https://mip.web.unity.com/img/lT1ITeioutjGgGNagkhi6p-5Ex1O_4m_V0e824AcrBc/w:1999/h:1125/q:75/f:avif/aHR0cHM6Ly9jZG4uc2FuaXR5LmlvL2ltYWdlcy9mdXZiampscC9wcm9kdWN0aW9uLzdiZmQwMTZkNDNkOWE0NmQzNWY2MWIwN2ExNzA3MTdkNGJmMjY1YmQtMTk5OXgxMTI1LmpwZw.avif)

The LOD 2 version of the asset for web-based viewing

Watch the 3D asset with LOD variations example [in the webinar](https://www.youtube.com/watch?v=TkX9B4-divg&t=2044s).

## Convert a legacy format library at scale

AI agents help build a converter for large libraries of OpenFlight files, a legacy format that’s not supported by most available tooling.

In a third example, [Jerome Maurey-Delaunay](https://uk.linkedin.com/in/jeromemaureydelaunay), Staff Solution Architect, works with AI agents to build a converter for large libraries of OpenFlight files. OpenFlight is a legacy format that’s not supported by most available tooling, including Unity Asset Transformer and Asset Manager.

Jerome built the converter in fewer than 12 active development hours over two days, using AI agents and MCP skills from the [Unity Industry AI Workflows GitHub repo](https://github.com/Unity-Technologies/industry-ai-workflows?tab=readme-ov-file). He estimates the agent did about 90% of the work.

After researching with AI, he uses OSG-Convert (OpenSceneGraph) to extract degrees-of-freedom metadata (moving parts), embedded textures, LOD definitions, and raw mesh data (.OBJ format). The agent also fixes axis alignment and UV coordinates, and converts structural metadata to JSON.

Using the Asset Transformer SDK, he rebuilds the asset with intact hierarchies, corrected pivot locations, and updated materials. Then he generates optimized .GLB and .USDZ files and automatically pushes them to the Unity Asset Manager.

He also prompts the agent to build a custom web application where users can drag and drop legacy files. The app validates assets to prevent duplicate processing. It provides a split-screen 3D viewer to inspect transformed assets, view metadata and hierarchies, test functional animations like propellers, and approve and reject results.

This example shows how AI helps to build a repeatable pipeline to convert data – even data that’s not natively supported by a tool. Unity Asset Manager and Pipeline Automation offer the infrastructure to turn this into a repeatable action that can be used and shared within an organization.

Watch the legacy format conversion example [in the webinar](https://www.youtube.com/watch?v=TkX9B4-divg&t=2770s).

## Turn a paper sketch into an automated pipeline

![A photograph of the sketch Simon created on paper that he uploads to an agent-created web interface that runs automated analyses and conversions to generate multi-format 3D files](https://mip.web.unity.com/img/K065NB3KSDwcRvm9e-J9zIhIYrYBaMF2jQOHgz5uDhI/w:1999/h:1125/q:75/f:avif/aHR0cHM6Ly9jZG4uc2FuaXR5LmlvL2ltYWdlcy9mdXZiampscC9wcm9kdWN0aW9uLzdlMTU3ZjA3MTFkNzcxMmU4YmNiMjU1N2EzZjUzOTdmYjdlZDg2N2YtMTk5OXgxMTI1LmpwZw.avif)

Simon uploads a photograph of the sketch he created to an agent-created web interface. The interface includes options to run automated analyses and conversions to generate multi-format 3D files.

How fast can you turn an idea in your head into a pipeline that is reusable, especially if you aren’t a pipeline developer?

Simon steps through a workflow that shows AI agents work faster and cheaper with text-based commands, compared to reading a graphical user interface (GUI).

He starts with a piece of paper where he outlines subassemblies and target output formats, such as .FBX, .GLB, .USD, mapped across high- and low-quality requirements.

He photographs his text-based sketch and uploads it to a web interface, created by an agent, that includes a sketch analysis component. The agent analyzes the diagram, recognizes the structure, and configures processing parameters for CAD files stored in the Asset Manager.

Automated Asset Transformer scripts then run in the cloud and generate all specified variations at once: subassemblies, individual parts, and high- and low-LOD exports in multiple formats.

Watch the paper sketch-to-pipeline-automation example [in the webinar](https://www.youtube.com/watch?v=TkX9B4-divg&t=3840s).

## Three principles to apply to your AI-led data prep workflows

- A human always stays in control of the process: Unity gives AI agents the tools to do their work and gives you interfaces to review, collaborate, and take over at any point.
- Spend tokens wisely: Use AI where you need intelligence and pipelines where you need repetition. You can assign a material by hand in seconds. Assigning 1,000 materials a week with AI gets expensive, so use Pipeline Automation for that job. Unity is open and extensible, so you can bring your own models through Unity CLI and choose the most cost-effective option.
- Aim for predictable outcomes and reliability: A creative experience can surprise you, but a production process can't. When you build a digital twin, rely on the pipeline. Define processes in a pipeline rather than only in a prompt, and use Unity tools to keep your data correct, current, and consistent over time.

## More resources

- Full webinar: [Break the skills bottleneck: Make 3D data prep self-serve](https://unity.com/resources/self-serve-3d-data-prep-webinar)
- [Unity Industry AI workflows GitHub repository](https://github.com/Unity-Technologies/industry-ai-workflows)
- Unity Documentation:
  - [Unity Asset Manager](https://docs.unity.com/en-us/asset-manager)
  - [Unity Pipeline Automation (beta)](https://docs.unity.com/en-us/cloud/automation/basic-concepts)
  - [Asset Transformer SDK](https://docs.unity.com/en-us/asset-transformer-sdk/latest)
- [A beginner's guide to Unity CLI and the Pipeline package](https://unity.com/resources/a-beginners-guide-to-unity-cli-and-the-pipeline-package).
- [Build an automated pipeline to convert CAD and other industrial files to optimized 3D assets](https://unity.com/resources/build-automated-cad-to-3d-asset-pipelines)
- [Real-time 3D with Unity Industry: What to vibe code with Unity CLI and when to rely on the foundational infrastructure](https://unity.com/blog/ai-vibe-coding-vs-buying-managed-infrastructure)

The Unity Industry toolchain is an ecosystem of tools and services for developing real-time 3D industrial applications. It includes Unity Asset Manager and Unity Asset Transformer for the conversion, optimization, organization, and versioning of 3D assets so they’re ready to use in real-time applications.
