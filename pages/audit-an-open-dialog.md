---
title: Audit a rendered dialog with Pa11y
description: Run Pa11y against the page your test has already opened.
permalink: /tutorials/audit-an-open-dialog/
---

# Audit a rendered dialog with Pa11y

An audit of a page before you open a dialog can miss issues inside it. Pass the
Puppeteer `browser` and `page` to Pa11y after opening the dialog. Set
`ignoreUrl: true` so the audit runs against the rendered page without
navigating again. [Pa11y JavaScript options][pa11y-options]

## Connect to a test browser

Use Node.js 24, Pa11y 10.0.0 and Puppeteer 25.19.0 for this example. Set
`PA11Y_CDP_URL` to the full browser-level WebSocket URL for a disposable
Chrome instance. For locally started Chrome, `/json/version` on its debugging
port gives you `webSocketDebuggerUrl`. For hosted Chrome, use the complete
endpoint issued for your browser. Some hosted URLs contain an access token.
Keep the URL in your environment and out of logs and source control.
[Puppeteer connection options][puppeteer-connect]

The example was checked with a local Chrome and with a hosted Chrome over WSS.
The hosted test used a browser-level WebSocket URL issued by Cloudbrowser.
[Cloudbrowser connection guide][hosted-endpoint]

```sh
npm install pa11y@10.0.0 puppeteer@25.19.0
node audit-dialog.cjs
```

## Check the page after interaction

Save this example as `audit-dialog.cjs`. The test page contains a dialog
with an unnamed button. The script opens the dialog, audits it with axe and
checks for a `button-name` issue.

```js
'use strict';

const assert = require('node:assert/strict');
const pa11y = require('pa11y');
const puppeteer = require('puppeteer');

async function auditDialog() {
	const browserWSEndpoint = process.env.PA11Y_CDP_URL;
	if (!browserWSEndpoint) {
		throw new Error('Set PA11Y_CDP_URL to the browser endpoint.');
	}

	const browser = await puppeteer.connect({browserWSEndpoint});
	try {
		const page = await browser.newPage();
		try {
			await page.setContent(`<!doctype html>
				<html lang="en"><title>Dialog audit fixture</title>
				<main>
					<h1>Preferences</h1>
					<button id="open">Open preferences</button>
					<dialog id="preferences" aria-label="Preferences">
						<button id="unnamed"></button>
					</dialog>
				</main>
				<script>
					document.querySelector('#open').addEventListener('click', () => {
						document.querySelector('#preferences').showModal();
					});
				</script></html>`);

			await page.click('#open');

			const results = await pa11y(page.url(), {
				browser,
				page,
				ignoreUrl: true,
				runners: ['axe']
			});
			assert.equal(await page.$eval('#preferences', dialog => dialog.open), true);
			assert.ok(results.issues.some(issue => issue.code === 'button-name'));
			console.log('Found an unnamed button in the open dialog.');
		} finally {
			await page.close();
		}
	} finally {
		await browser.disconnect();
	}
}

auditDialog().catch(error => {
	console.error(`Audit failed (${error.name}). Check the endpoint and test page.`);
	process.exitCode = 1;
});
```

On a page with a normal HTTP URL, setting `ignoreUrl: false` makes Pa11y
navigate again. During the test, that closed the dialog and removed the
`button-name` result. Pa11y leaves the dialog open when it skips navigation. It
can still change the viewport and inject its runner, so use a separate test
tab. For repeated audits, start each run with a new Puppeteer page.

The script closes its own tab and disconnects. Use the host's controls to
stop the browser when you are done with it. [Puppeteer browser methods][browser-api]

[pa11y-options]: https://github.com/pa11y/pa11y#ignoreurl-boolean
[puppeteer-connect]: https://pptr.dev/api/puppeteer.connectoptions
[hosted-endpoint]: https://cloudbrowser.tv/docs/connections
[browser-api]: https://pptr.dev/api/puppeteer.browser

