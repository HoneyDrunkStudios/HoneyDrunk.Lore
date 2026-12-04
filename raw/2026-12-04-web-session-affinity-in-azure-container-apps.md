---
source: "https://learn.microsoft.com/en-us/azure/container-apps/sticky-sessions"
title: "Session Affinity in Azure Container Apps"
author: "craigshoemaker"
date_published: "unknown"
date_clipped: "2026-12-04"
category: "Azure & Cloud"
source_type: "web"
source_page_date: "2025-05-29"
additional_categories: ["Software Architecture"]
---

# Session Affinity in Azure Container Apps

Session affinity, also known as sticky sessions, is a feature that allows you to route all requests from a client to the same replica. This feature is useful for stateful applications that require a consistent connection to the same replica.

Session stickiness is enforced using HTTP cookies. This feature is available in single revision mode when HTTP ingress is enabled. A client might be routed to a new replica if the previous replica is no longer available.

If your app doesn't require session affinity, we recommend that you don't enable it. With session affinity disabled, ingress distributes requests more evenly across replicas improving the performance of your app.

Note

Session affinity is only supported when your app is in [single revision mode](https://learn.microsoft.com/en-us/azure/container-apps/revisions#revision-modes) and the ingress type is HTTP.

## Configure session affinity

Session affinity is configured by setting the `affinity` property in the `ingress.stickySessions` configuration section. The following example shows how to configure session affinity for a container app:

```
{
  ...
  "configuration": {
      "ingress": {
          "external": true,
          "targetPort": 80,
          "transport": "auto",
          "stickySessions": {
              "affinity": "sticky"
          }
      }
  }
}
```

You can enable session affinity when you create your container app via the Azure portal. To enable session affinity:

1. Start at the [Azure portal](https://portal.azure.com/#home) home page, search for **Container Apps** in the top search bar.
2. Select **Container Apps** in the search results and select the **Create** button.
3. In the *Basics* and *Container* tabs, provide all required values in each section, and then select the **Ingress** tab.
4. In the *Application ingress settings* section, set *Ingress* to **Enabled**. Once enabled, the *Session affinity* setting becomes available.
5. For *Session affinity* select **Enabled**.

![Screenshot of the session affinity setting in Create Container App page.](https://learn.microsoft.com/en-us/azure/container-apps/media/ingress/screenshot-session-affinity.png)

You can also enable or disable session affinity after your container app is created. To enable session affinity:

1. Go to your app in the portal.
2. Select **Ingress**.
3. You can enable or disable **Session affinity** by selecting or deselecting **Enabled**.
4. Select **Save**.

![Screenshot of session affinity session on Ingress page.](https://learn.microsoft.com/en-us/azure/container-apps/media/ingress/screenshot-ingress-session-affinity.png)

## Next steps

[Configure ingress](https://learn.microsoft.com/en-us/azure/container-apps/ingress-how-to)
