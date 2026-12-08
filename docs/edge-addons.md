# Publishing Quipendo on Microsoft Edge Add-ons

Edge is Chromium, so it runs the Chrome package unchanged. [Microsoft's porting guide](https://learn.microsoft.com/en-us/microsoft-edge/extensions/developer-guide/port-chrome-extension) asks for two things: no `update_url` in the manifest, and no mention of Chrome in the name or description. This package has neither. The listing fields match Chrome's, so this page covers only what differs; the text to paste is in [chrome-web-store.md](chrome-web-store.md).

## Tested in Edge

Microsoft Edge 158 on macOS (headless, throwaway profile) and on a Linux CI runner, 8 Dec 2026:

- `npm run e2e:edge`: the whole browser suite, 38 passed and 4 skipped, the same as bundled Chromium. `npm run smoke:edge`: the minified package opens, shows the demo and previews a document. CI runs both in the `e2e-edge` job.
- The reviewer's steps ([reviewing.md](reviewing.md)) on the released `quipendo-chrome-v0.1.0.zip`, whose checksum matches the release: the read-only rule is installed, the demo opens without a token, the preview draws the document, the scan lists 13 documents in 9 folders, the exported `.zip` equals [`examples/sample-output`](../examples/sample-output) file for file (timestamps and the version number masked), no http, https or ws request is made, and the extension page logs no error or warning. `edge://extensions` lists it with no *Errors* button.
- Not tested: pressing the real toolbar button (a script cannot; the background handler is covered through a test message) and choosing a real folder (the native picker; the suite uses a test folder).
- By hand: `edge://extensions`, turn on *Developer mode*, *Load unpacked*, pick `dist/`. An Edge managed by an employer may block that.

## Before you start

1. **A Microsoft account.** Partner Center takes a personal Microsoft account, or [a personal GitHub account](https://learn.microsoft.com/en-us/microsoft-edge/extensions/publish/github) (*Sign-in options*, then *Sign in with GitHub*; Microsoft creates and links the account). Work or school accounts are not supported.
2. **Register for the Edge program** ([steps](https://learn.microsoft.com/en-us/microsoft-edge/extensions/publish/create-dev-account), updated 2 Sep 2026): Partner Center, *Account settings*, *Programs*, *Microsoft Edge*, *Get started*. It is free. The country and the account type cannot be changed afterwards. An *Individual* account only has its publisher display name checked; a *Company* account takes days to weeks. The publisher display name, the *Website* and the *Support contact* are shown on the listing. Accepting the Microsoft Store App Developer Agreement is yours to do.
3. **If creating the account is blocked.** On 8 Dec 2026 a new sign-up from a fresh browser profile got "Account creation has been blocked". Microsoft [suggests](https://support.microsoft.com/en-gb/accounts-billing/manage/account-creation-has-been-blocked) another device, clearing the cache, another browser, no private mode and JavaScript on. Signing in with GitHub is the other way in.
4. **The package** is the `quipendo-chrome-<version>.zip` of the release, unchanged. The images are in [`assets/store/`](../assets/store); `npm run icons` redraws the logo.

## Listing

The steps are in [Microsoft's guide](https://learn.microsoft.com/en-us/microsoft-edge/extensions/publish/publish-extension) (updated 23 Nov 2026).

- **Availability:** Public, all markets.
- **Properties:** *Category* Productivity; *Website* `https://github.com/aarjav1714/quipendo` (it must be your own page, not the listing); *Support contact detail* `https://github.com/aarjav1714/quipendo/issues`; *Mature content* off.
- **Privacy:** the same as Chrome's [Privacy tab](chrome-web-store.md#privacy-tab): single purpose, a justification for each permission, *No, I am not using remote code*, the same four data types and the privacy policy URL. The three certifications ("I certify that the following disclosures are true") are yours to tick.
- **Store listing (English):**
  - *Description*: Chrome's (2,371 characters; Edge wants 250 to 10,000, and [no names of other browsers](https://learn.microsoft.com/en-us/legal/microsoft-edge/extensions/developer-policies#112-describe-your-extension)).
  - *Extension logo*: `edge-logo-300.png` (300 x 300; 128 x 128 is the minimum).
  - *Small promotional tile*: `promo-tile-440x280.jpg`. *Large promotional tile*: `marquee-1400x560.jpg`.
  - *Screenshots*: the five `screenshot-*.jpg` (1280 x 800; up to six).
  - *Search terms* (at most seven, 30 characters each, 21 words in all): `quip export`, `quip to markdown`, `markdown export`, `obsidian`, `document backup`, `kanban board`, `spreadsheet export`.
  - The name and the short description come from `manifest.json` and are read-only there.
- **Notes for certification:** paste the *Microsoft Edge Add-ons, Notes for certification* block from [reviewing.md](reviewing.md#ready-to-paste-text). [Policy 1.3.1](https://learn.microsoft.com/en-us/legal/microsoft-edge/extensions/developer-policies#131-user-credentials) wants test credentials or the reason none can be given; the block gives the reason and the demo.

Then *Publish*, which is enabled once each language shows *Complete*. Certification takes up to seven business days; the status then changes to *In the Store*.

## Risks to know about

- **The name.** The Chrome [name risk](chrome-web-store.md#risks-to-know-about) applies. Edge's [policy 2.2](https://learn.microsoft.com/en-us/legal/microsoft-edge/extensions/developer-policies#22-content-including-names-logos-and-original-and-third-party-content) wants content and metadata created, licensed or otherwise lawfully used, and [1.1.2](https://learn.microsoft.com/en-us/legal/microsoft-edge/extensions/developer-policies#112-describe-your-extension) forbids a name that suggests another entity. Unlike Firefox's add-on id, the name can be changed later by uploading a package with a new `name`.
- **Other browsers.** Policy 1.1.2 says an extension "must not reference other browsers", and [1.5.2](https://learn.microsoft.com/en-us/legal/microsoft-edge/extensions/developer-policies#152-maintain-a-privacy-policy) says the privacy policy "should primarily refer to the Microsoft Edge browser". The listing text and the screenshots name no browser, and [PRIVACY.md](../PRIVACY.md) names Edge first and cites Edge's personal information rules.
- **Certification is manual and can reject.** The notes are the lever; keep the demo working.

## Checklist

- [ ] Microsoft account, and the Edge program registered (verification email received)
- [ ] Package uploaded (the same zip as Chrome)
- [ ] Availability and Properties filled in
- [ ] Privacy: purpose, justifications, no remote code, data types, certifications, policy URL
- [ ] Description, logo, tiles, five screenshots, search terms
- [ ] Notes for certification pasted
- [ ] Publish; status *In the Store*
