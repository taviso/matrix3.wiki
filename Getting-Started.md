> Note: This document was written by a human, not by AI.

# Installation

You can install matrix<sup>3</sup> from the Chrome Web Store, just click the button below.

[![Chrome Web Store Version](https://img.shields.io/chrome-web-store/v/hpdmcogknijiaifojoidaffonhefmkgo?style=for-the-badge&logo=chromewebstore&logoColor=yellow&logoSize=auto&color=lightgreen)](https://chromewebstore.google.com/detail/matrix%C2%B3/hpdmcogknijiaifojoidaffonhefmkgo)

# Usage

After you install matrix<sup>3</sup>, you should see a new icon in the toolbar, you might need to click the 🧩 icon to see it!

<img width="92" height="66" alt="{612BA125-BD8F-43F7-9CDB-1805E416C332}" src="https://github.com/user-attachments/assets/c899df53-8039-4c1c-b6d9-a62522664c9d" />

By default, matrix<sup>3</sup> operates in *Permissive* mode, it won't block any websites from working normally unless you ask it to. If you find a website you would like to restrict, you can click the icon and the *side panel* should open.

If you want matrix<sup>3</sup> to disable things like scripts, fonts or frames by default, switch to the **Options** panel, and choose how strict you would like the default policy.

> Note: Because matrix<sup>3</sup> can *never* increase the privileges of a site (only reduce them), it's quite safe to experiment!

## Side Panel

The side panel opens to the **Report** panel by default, this lets you configure permissions for the active website.

### Report Panel

#### Understanding Sources, Directives and Violations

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

That *will* work, but if you *also* enabled `'unsafe-eval'` and set <abbr title="connect-src">🔌</abbr> to `https:`, the site can connect to any other website, fetch the code, then use `eval()` to run the code! That might not be what you intended, so the `unsafe-` prefix reminds you.

> Note: Because matrix<sup>3</sup> can *never* increase the privileges of a site (only reduce them), it's quite safe to experiment!

### Violations

If the site tries to use any privileges that you haven't granted, matrix<sup>3</sup> can detect this and highlights those permissions in orange.

<img width="369" height="207" alt="image" src="https://github.com/user-attachments/assets/9054131e-2e47-4c82-8753-5ca7f4e6a12f" />

In this example, the site wanted to register a <abbr title="A persistent background script">Service Worker</abbr> from `'self'` (i.e. the current website), load a script from a third party domain, and then fetch data from another domain.

If the site doesn't work, you can choose to allow these requests then reload the page by clicking `Reload`.

### Session and Dynamic Rules

Every change you make to site permissions creates a temporary *Session* rule. That means it isn't permanent and only lasts while the browser is running.

The next time you start Chrome it will revert back to normal!

If you ***do*** want a change to be permanent, you can click the `Commit` button - this converts it into a *Dynamic* rule that Chrome remembers.

<img width="372" height="195" alt="{0D50043F-D9B6-459B-9B66-B76B0FCBAF8A}" src="https://github.com/user-attachments/assets/38d6b293-e8d9-41c9-a9ec-3bd55855910f" />

> Note: If you make a mistake, don't worry! You can click `Uncommit` to undo that operation!

- You can also click `Abandon` to throw all your temporary changes to the current site away.
  - If there was a saved rule Chrome will revert to using that. If not, the site will start using the default rules again.
- If you want to throw away all rules (temporary or permanent) for this site, click `Reset`.
  - Chrome will start using the defaults again on the next reload.

#### Disabling Rules

If a site just isn't working, and you don't have time to troubleshoot, another option is to click `Disable`.

This will temporarily disable matrix<sup>3</sup> on the current tab only - other tabs continue to work normally!

Remember this is per-tab, so even navigating to another site won't resume your rules!

Click `Resume` or close the tab to continue when you're finished.

#### Sandboxing

The Sandbox Directives section allows you to enable extra restrictions for websites. The full list of restrictions is described [here](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/sandbox), but scripts, forms, cookies and downloads are all disabled by default.

<img width="369" height="306" alt="{3835347E-AE77-4906-8013-D3230B52A69F}" src="https://github.com/user-attachments/assets/8bd9f2eb-fd55-4be5-bb44-a7cbbae1f3c4" />

> Note: The list of exceptions is hidden if the sandbox is disabled, enable it to see them all!

If you ***do*** enable scripts, by default they're executed in a special isolated origin that restricts what they can do. Many simple sites will work just fine, but more complex sites might need you to enable `Allow Same Origin` as well.

If you decide to disable the sandbox entirely, matrix<sup>3</sup> will make sure a sensible default policy is configured, which you can then adjust however you like.

#### Server Suggested Policies

Many sites will provide their own security policy, you can click **Server Suggested Policy** to see what policy the server claims it needs.

This will usually be far more than it *actually* needs! It might be useful to view it, make adjustments and click *Accept* to use it as your own base policy.

<img width="504" height="217" alt="{694B7A1D-B77D-4F1E-9410-C994D55BE2BD}" src="https://github.com/user-attachments/assets/0e16132c-b7b2-4b5b-a533-6ebf3e97a53d" />

> Note: You can just ignore the Server Suggested Policy if you like!

You might also see a list of extra security directives the server requests. These directives are not managed by matrix<sup>3</sup>, but they are automatically enforced and just reported to be informative.

<img width="496" height="172" alt="{53E10B9D-5993-4FF1-823C-10243D247A70}" src="https://github.com/user-attachments/assets/24489987-c872-416a-85cb-b334e855d81b" />

The way matrix<sup>3</sup> works is by adding *additional* restrictions, so we will never weaken a policy provided by the site - only make it more restrictive. This is a core concept in CSP, multiple policies are always [additive](https://www.w3.org/TR/CSP3/#multiple-policies).

### Rules Panel

The rules panel allows you to search and manage all your saved rules. 

<img width="379" height="418" alt="{71D168B0-F7E9-4C70-B889-42583D5CB8C6}" src="https://github.com/user-attachments/assets/fbdad1d8-d0c2-467d-8802-edfce954bc92" />

The sections are divided into *Session* rules (temporary rules that are discarded when you exit Chrome), and *Dynamic* rules (permanent rules).

You can search your rules by entering some search terms in the `Filter...` text box, and hover the mouse over the icons to see the allowed sources for each directive.

#### Actions

The buttons below each section allow you to Commit (make permanent), Remove (Delete) or Uncommit (make temporary). You can also Invert your selection.

#### Static Rulesets

You can't modify the Static Rulesets, but you can see which rulesets are enabled by scrolling to the end of the rules panel. These rulesets are controlled by the policy you've selected in the *Options* panel.

<img width="377" height="189" alt="{08FBC5FF-4E8B-4468-A6AB-AD97E699C315}" src="https://github.com/user-attachments/assets/542565e5-45c7-47bb-b587-938d0ee3add3" />
