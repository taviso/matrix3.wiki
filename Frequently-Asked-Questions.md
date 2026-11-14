### Q. I don't see any violations in the Report panel, but a site isn't working!

The number one explanation for this is `Service Workers` or `Shared Workers`. These are web features that allow a website to create persistent background scripts.

When a website registers a Service Worker, the Content Security Policy specified at the time the script was loaded applies for the lifetime of the worker, even if you later change the policy and reload the page. This means the observed behavior of the page and the report panel appear to be out of sync.

To help solve this, matrix³ added an indicator icon (🔧) to the Report panel when a Service Worker is detected. In some cases, we can also stop it so that it registers again with the new policy.

Another possibility is another extension (like an adblocker) is using `Proxy` objects in content scripts to intercept requests so it can analyze them. Chrome thinks the request is coming from an extension and not the site, and so doesn't generate the report we need.

If you don't want to disable the adblocker or matrix³ temporarily, you can open the console and see the violation yourself, e.g.:

```
Connecting to 'https://www.foo.com' violates the following Content Security Policy directive: "connect-src 'self' http://*.bar.com". The action has been blocked.
```

In this case, you can see `connect-src` requires `*.foo.com`. You can create custom rules from the `Groups` panel, if the source is not already visible.

A third possibility is you're browsing in `sandbox` mode. In this case, you must disable `sandbox` to get reports - Chrome simply doesn't report violations when the sandbox is enabled, we can't access them. Don't worry, matrix³ defaults to a safe default policy when you disable the sandbox, so you can slowly enable more features until the site works.