<p align="center"><img src="https://leaningtech.com/wp-content/uploads/2021/02/cheerpx_logo_whitebg-300x77.png" width="300"></p>

# CheerpX for Flash - run Flash content in the browser without the Flash Player

CheerpX for Flash is a flash emulator that runs entirely within the browser tab via Javascript and WebAssembly. This allows users to run flash content with no modification to their browsers, and doesn't require any modification to the original flash source code to work. CheerpX for Flash is injected via a single line of Javascript.

**Our latest release:** ![Latest version](https://img.shields.io/badge/2021--04--24-v23-green)

[**Main project link**](https://leaningtech.com/cheerpx-for-flash)

## How does CheerpX for Flash work?

<p align="center"><img src="https://leaningtech.com/wp-content/uploads/2021/02/treeFlash.gif" width="450"></p>

**CheerpX for Flash is constituted of three components:**

1. **The Flash runtime, created by Adobe.** This is a commercial build of the Adobe Flash runtime, provided directly by Harman (the maintainer of Flash). This allows any existing, unmodified application to run with CheerpX for Flash, with no deadlines.
2. **CheerpX** The Flash runtime is run by an HTML5 ’emulator’ based on CheerpX, on the user browser. It executes fully client-side, without the user noticing. CheerpX has many applications, but we use it in this case to emulate the Flash player.
3. **HTTP Hosting** The Flash Player and CheerpX are hosted on any HTTP server. CheerpX for Flash is integrated on any Flash HTML5 page by adding a one-line script to the page, the same way as any other external Javascript URL.

## Why should I use CheerpX for Flash?

1. CheerpX for Flash allows you to continue supporting your internal, customer-facing or public-facing applications after the deprecation of Flash, without doing a full HTML5 rewrite.
2. CheerpX for Flash works on modern browsers, reducing the risks of keeping a legacy browser running. Thanks to HTML5 sandboxing, it radically improves safety compared to the Flash player.
3. CheerpX for Flash can be used for external B2B and B2C applications, as it doesn’t require users to download or install anything specific to your application.
4. CheerpX for Flash is easy to integrate and doesn't require any modifications to be made to the original application.

## What is CheerpX for Flash?

**In the simplest terms you can break CheerpX for Flash down to:**

1. **The Flash Runtime** CheerpX for Flash runs the Adobe Flash Player and its runtime in WebAssembly. This means 100% compatibility with Flash, and requires a commercial redistribution licence.
2. **The latest WebAssembly-based technology** Based on our HTML5 virtualization technology CheerpX, it allows existing Flash applications to be supported on modern browsers after 2020.
3. **Added to any web page via Javascript** CheerpX can be easily integrated on any HTML page with Flash, whether you developed the software or are just integrating it.
4. **Served over a simple HTTP server** You can host CheerpX on public or private clouds, or private airgapped networks. CheerpX does not require a backend other than an HTTP server.

## Getting Started

CheerpX is currently in early development. To learn more about how you can get started, [speak to our team](https://leaningtech.com/contact-us/?subject=CheerpX%20for%20Flash%20information%20request#mailus).

If you have already spoken to us and are beginning to test CheerpX, please refer to the following pages:

1. [CheerpX Tutorial](Tutorial)
2. [Getting Started](Getting-Started)
3. [How Things Work](How-It-Works)
4. [CheerpX Native Bridge](Native-Bridge)
5. [Chrome Extension](Chrome-Extension)

## Bugs and Questions

Please report any bugs on your dedicated Asana portal. Feel free to @ an engineer, sometimes the notifications will slip through the cracks.

For any further questions, please [get in touch](https://leaningtech.com/contact-us/?subject=CheerpX%20for%20Flash%20information%20request#mailus) with us or read our [FAQ's](Frequently-Asked-Questions).
