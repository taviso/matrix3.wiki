### Q. I don't see any violations in the Report panel, but a site isn't working!

#### Web Workers

The number one explanation for this is `Service Workers` or `Shared Workers`. These are web features that allow a website to create persistent background scripts. 

When a website registers a Service Worker, the Content Security Policy specified at the time the script was loaded applies for the lifetime of the worker, even if you later change the policy and reload the page. This means the observed behavior of the page and the report panel appear to be out of sync.

To help solve this, matrix<sup>3</sup> added an indicator icon (🔧) to the Report panel when a Service Worker is detected. In some cases, we can also stop it so that it registers again with the new policy.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/92eb8c14-5498-4d3f-80e8-e4f80567f910" />

> Note: You can control which websites are allowed to create Web Workers with the `worker-src` directive, set it to `'none'` to disable them.

#### Extensions

Another possibility is another extension (like an adblocker) is using `Proxy` objects in content scripts to intercept requests so it can analyze them. Chrome thinks the request is coming from an extension and not the site, and so doesn't generate the report we need.

If you don't want to disable the adblocker or matrix<sup>3</sup> temporarily, you can open the console with <kbd>F12</kbd>, and see the violation yourself, e.g.:

```
Connecting to 'https://www.foo.com' violates the following Content Security Policy directive: "connect-src 'self' http://*.bar.com". The action has been blocked.
```

In this case, you can see `connect-src` requires `*.foo.com`. You can create custom rules from the `Groups` panel, if the source is not already visible.

> Note: If you're using uBlock Origin Lite, temporarily switching to "Basic" mode is enough.

#### Sandbox

A third possibility is you're browsing with the `sandbox` directive enabled. In this case, you must disable it to get reports - Chrome simply doesn't report violations when the sandbox is enabled, we can't access them. Don't worry, matrix<sup>3</sup> defaults to a safe default policy when you disable the sandbox, so you can slowly enable more features until the site works.

<img width="300" height="338" alt="image" src="https://github.com/user-attachments/assets/497ba705-52eb-47c1-a2e7-6824e445d86a" />

### Q. What does `unsafe` mean, should I enable it?

The term `unsafe` comes from the <abbr title="Content Security Policy">CSP</abbr> specification, don't worry, it's not dangerous! It's *unsafe* because it might defeat what you were trying to achieve with your policy!

For example, `unsafe-eval` means that the site can use `eval()`, which turns strings into javascript.

Let's say you don't want a site to load any scripts from third parties, you could set <abbr title="script-src">📜</abbr> `'self'` only.

That will work, but if you *also* enabled `unsafe-eval` and <abbr title="connect-src">🔌</abbr> to `https:`, the site can connect to another website, fetch the code, then `eval()` it!
