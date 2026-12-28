## How to install it?

There are two ways to install the Syncfy Authentication Widget

### _[1] Using Node Package Manager:_

The first step is to install [@syncfy/authentication-widget](https://www.npmjs.com/package/@syncfy/authentication-widget) with NPM:

```bash
npm install --save @syncfy/authentication-widget
```

And then import the widget styles to your app:

```css
@import "@syncfy/authentication-widget/dist/syncfy-authentication-widget.css";
```

And finally get access to the `SyncfyWidget` class by importing it:

```javascript
import SyncfyWidget from "@syncfy/authentication-widget";
```

#### ⚠️ Environment Compatibility

If you are using modern build tools (like Vite in Angular 16+ or Next.js), you may encounter a ReferenceError: global is not defined. This happens because modern environments do not include Node.js polyfills by default.
To resolve this, add the following shim to your project's entry point (e.g., polyfills.ts, main.ts, or layout.tsx):

```
// Fix for "global is not defined"

if (typeof global === 'undefined') {
  (window as any).global = window;
}
```

### _[2] Using CDN:_

To install it via CDN import the following files in your _index.html_ file:

Add this line in the `<head>` element:

```html
<link
  rel="stylesheet"
  href="https://syncfy.com/widget/v3/syncfy-authentication-widget.css"
/>
```

And add this line in the `<body>` element:

```html
<script
  type="text/javascript"
  src="https://syncfy.com/widget/v3/syncfy-authentication-widget.js"
></script>
```

This will expose the `SyncfyWidget` class in the global window object.

#### Pin a version (recommended for production)

The `syncfy.com/widget/v3/` files change with every release. To load an exact version, and have the browser reject the file if its content is altered, use a fixed version with the `integrity` attribute:

```html
<link
  rel="stylesheet"
  href="https://cdn.jsdelivr.net/npm/@syncfy/authentication-widget@2.2.4/dist/syncfy-authentication-widget.css"
  integrity="sha384-qAijcEHVvfueFCrmKAspOEVimM1ac1J7LMS0PD203/rEou7F+4n8Fqus1EKcTRnF"
  crossorigin="anonymous"
/>
<script
  src="https://cdn.jsdelivr.net/npm/@syncfy/authentication-widget@2.2.4/dist/syncfy-authentication-widget.umd.js"
  integrity="sha384-0usDufekVPU0uSO7ADQI+pLr6gkJCfC17MvIbVGELdnN5DQyghvX1pFnlF9rwI44"
  crossorigin="anonymous"
></script>
```

A pinned version does not receive fixes automatically. When you upgrade, change the version and both `integrity` values.

---

<br />

## Where can I use it?

First of all, since the widget is coded in vanilla JavaScript, you can use it in any web application, no matter what framework you use (React, Vue, Angular, jQuery, etc).

To use the widget, follow this checklist:

- Sign up for your Syncfy API account to get your API keys.
- Create a session token. For this, refer to the [Syncfy API documentation](<https://syncfy.com/w/en/sync/public/app/(section:docs/mx/sync/api/sessions)>) on how to create a session and obtain a token (you will need your API keys).
- In your frontend application, import the Syncfy Widget files (.js and .css) or install the widget using NPM.
- Configure the widget as desired and instantiate it using the token you already have.
- Start adding or updating credentials—and that's it!

---

<br />

## What can I do with the Syncfy Widget?

You can use the _Syncfy Widget_ for the following use cases:

- **To create a credential:** Use the Syncfy Widget to create a new credential, that is, to connect to a bank or site for the first time.
- **To update an existing credential:** Use the Syncfy Widget to update an existing credential, such as updating the username, password, etc., of a credential you added in the past.
- **To re-sync credentials:** Keep a credential up to date by forcing the synchronization process whenever your end-users desire, or periodically run the synchronization for credentials that require a token (two-factor authentication).

---

<br />

## Where can I learn how to implement it and customize it?

There is plenty of documentation and resources that will help you implement the Syncfy Widget, namely:

- Widget Configuration: how to configure the widget.
- Widget Methods: the methods you can use to set up and manipulate the widget.
- Widget Events: how to catch events and handle communication between the widget and your application.
- Widget Use Cases: how to set up the widget for different cases.
- Widget Examples: see some examples.
