> Note: This document was written by a human, not by AI.

# Installation

You can install matrix<sup>3</sup> from the Chrome Web Store, just click the button below.

[![Chrome Web Store Version](https://img.shields.io/chrome-web-store/v/hpdmcogknijiaifojoidaffonhefmkgo?style=for-the-badge&logo=chromewebstore&logoColor=yellow&logoSize=auto&color=lightgreen)](https://chromewebstore.google.com/detail/matrix%C2%B3/hpdmcogknijiaifojoidaffonhefmkgo)

# Usage

After you install matrix<sup>3</sup>, you should see a new icon in the toolbar, you might need to click the 🧩 icon to see it!

<img width="92" height="66" alt="{612BA125-BD8F-43F7-9CDB-1805E416C332}" src="https://github.com/user-attachments/assets/c899df53-8039-4c1c-b6d9-a62522664c9d" />

By default, matrix<sup>3</sup> operates in *Permissive* mode, it won't block any websites from working normally unless you ask it to. If you find a website you would like to restrict, you can click the icon and the *side panel* should open.

If you want matrix<sup>3</sup> to disable things like scripts, fonts or frames by default, switch to the **Options** panel, and choose how strict you would like the default policy.

## Side Panel

The side panel opens to the **Report** panel by default, this lets you configure permissions for the active website.

### Report Panel

#### Understanding Sources, Directives and Violations.

The *Source Directives* table describes all the permissions the website has at a glance.

<img width="366" height="116" alt="{3CDD32EF-627C-4AFC-A724-53A4A3DD61FD}" src="https://github.com/user-attachments/assets/97c85d34-39e3-49fb-99ab-495157b0e97b" />

The tabs at the top let you choose which <abbr title="The domain or hostname of the website">*Origin*</abbr> you are viewing permissions for. Most websites will only have one tab, but if there is embedded content from other sites there could be more.

Each icon in the **Source** row represents a different permission that you can Grant or Deny the website, you can hover the mouse over each checkbox to see a description.

* The 📜 icon is `script-src`, it controls where javascript is allowed to come from.
* The 🦚 icon is `style-src`, it controls where stylesheets are allowed.
* The 🖼️ icon is `img-src`, it controls where images can be loaded from.

You can control fonts, frames, media (audio and video), and many others.

> Note: matrix<sup>3</sup> uses Content Security Policy (CSP) to control websites, if you're interested in technical details, this [guide](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP) is a good introduction.

The **Source** column describes where websites are allowed to load those sub resources from. For example, if you check `'none'` under <abbr title="script-src">📜</abbr>, then *no* scripts are ever allowed.

* `'none'` means this permission is never granted, without any exceptions.
* `'self'` means the current site can provide this resource, but no third parties.
* `https:` means *any* third party can provide this resource, so long as it's loaded securely.
  * You can also be more specific, `https://*.example.com` means that any `example.com` subdomain can provide this resource.

There are also some other sources that you might run into like `'unsafe-eval'` and `'unsafe-inline'`.

##### Unsafe

The term `unsafe` comes from the <abbr title="Content Security Policy">CSP</abbr> specification, don't worry, it's not dangerous! It's *unsafe* because it might defeat what you were trying to achieve with your policy!

For example, `'unsafe-eval'` means that the site can use `eval()`, which turns strings into javascript.

Let's say you don't want a site to load any scripts from third parties, you could set <abbr title="script-src">📜</abbr> to `'self'` only.

That *will* work, but if you *also* enabled `'unsafe-eval'` and set <abbr title="connect-src">🔌</abbr> to `https:`, the site can connect to any other website, fetch the code, then use `eval()` to run the code! That might not be what you intended, so the `unsafe-` prefix reminds you!

> Note: Because matrix<sup>3</sup> can *never* increase the privileges of a site (only reduce them), it's quite safe to experiment! The worst possible result if you make a mistake is the site runs with normal permissions as if you had never installed matrix<sup>3</sup>.

- Session and Dynamic

- Sandboxing
- Server Suggested Policies
