---
source: "https://blog.github.com/changelog/2026-11-30-deprecating-redirect-uri-fragments-for-oauth-and-github-apps/"
title: "Deprecating redirect URI fragments for OAuth and GitHub Apps"
author: "GitHub"
date_published: "2026-11-30"
date_clipped: "2026-12-02"
category: "Security & Ethical Hacking"
source_type: "rss"
---

# Deprecating redirect URI fragments for OAuth and GitHub Apps

> Capture note: Readable article text fetched directly over HTTPS. Navigation, comments, images and embedded media omitted; figure-only details remain at the original source. Claims and benchmarks are the source authors' reports.

Starting February 1, 2027, GitHub will reject OAuth authorization requests that use a redirect URI containing a URL fragment. If your app’s callback URL includes a fragment, remove it now to avoid disruption.

Redirect URIs with fragments aren’t part of the OAuth 2.0 specification ([RFC 6749 section 3.1.2.3](https://www.rfc-editor.org/info/rfc6749/) compliance) and introduce a security risk, since a fragment can be used to intercept an authorization code or token during a redirect. If your GitHub App or OAuth app registers a callback URL containing a `#` fragment, you’re affected by these changes.

After the enforcement of the deprecation, developers will no longer be able to register or use a redirect URI that contains a URL fragment. In the meantime, you’ll see a warning in your app’s settings, and users signing in through your app will see a caution message.

These changes apply to github.com across the Free, Team, and Enterprise Cloud plans and are not applicable to GitHub Enterprise Server.

Learn more about [user authorization callback URLs in GitHub Apps](https://docs.github.com/enterprise-cloud@latest/apps/creating-github-apps/registering-a-github-app/about-the-user-authorization-callback-url) and [OAuth apps](https://docs.github.com/enterprise-cloud@latest/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps#redirect-urls).
