# AltStore PAL source

[`source.json`](source.json) is the AltStore PAL listing for Rücklicht. The app uses bundle ID `luckylucy.ruecklicht.ios` and App Store Connect Apple ID `6840854640`. Keep that Apple ID as `marketplaceID` across releases.

## Get the approved package

1. Upload the tagged build using the [Rücklicht distribution guide](https://github.com/luckydonald/rucklicht/blob/mane/docs/distribution.md#upload-to-app-store-connect). Enable AltStore PAL for app record `6840854640` and submit the intended build for **Notarization** for PAL-only distribution or **App Store** review for both stores.
2. After approval, open **App Store Connect → Rucklicht → Distribution → History** and copy the **Alternative Distribution Package ID** beside the approved version. The ADP ID is specific to that version. [Apple’s ADP ID instructions](https://developer.apple.com/help/app-store-connect/managing-alternative-distribution/get-an-alternative-distribution-package-id/)
3. Look up the ADP ID using `GET https://api.altstore.io/adps/<ADP_ID>`. If automatic marketplace notifications are off, send the ID in the `adpID` field to `POST https://api.altstore.io/adps` to start processing. Once processing finishes, use the `downloadURL` returned by the API to download and extract the package. [AltStore’s ADP API](https://faq.altstore.io/developers/rest-api#download-adp)
4. Host the extracted files at a permanent HTTPS location for the version, such as `adp/1.0-1/` under your site. Preserve the directory layout and file contents, including `manifest.json` and its signature. Use the hosted `manifest.json` URL in the source. [AltStore PAL publishing guide](https://faq.altstore.io/developers/distribute-with-altstore-pal)

## Update `source.json`

For the first release, fill in the draft entry once the package is hosted. For each update after that, insert a new entry at the beginning of the app’s `versions` array and keep the older entries and their package URLs available.

| Field | Value |
| --- | --- |
| `version` | The approved build’s `CFBundleShortVersionString`, such as `1.0` |
| `buildVersion` | The approved build’s `CFBundleVersion`, such as `1` |
| `date` | Release date in ISO 8601 format |
| `localizedDescription` | Optional notes about the release |
| `downloadURL` | Public HTTPS URL of the hosted ADP’s `manifest.json` |
| `size` | Byte size of an IPA variant from the extracted ADP |

Both version fields are strings and must match the Apple build exactly. Each new entry needs a different `version` or `buildVersion`. AltStore uses array order to find the latest compatible release. [Source field reference](https://faq.altstore.io/developers/make-a-source#app-versions) · [Update instructions](https://faq.altstore.io/developers/updating-apps)

## Publish and verify

1. Run `jq empty source.json` to check the JSON syntax. Confirm the release entry has an HTTPS manifest URL and a positive `size` before publishing.
2. Publish `source.json` at a stable public HTTPS URL. For GitHub Pages, configure **Settings → Pages → Deploy from a branch** with `mane` and `/(root)`. The project site URL for the feed is `https://luckydonald.github.io/altstore.source/source.json` once Pages is configured and deployed. The package can be hosted on the same site or on a separate HTTPS host. [GitHub Pages publishing setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
3. Check that the public feed and manifest both load. Add the feed URL in AltStore PAL on the iPad and verify that the app installs or updates to the intended version.

AltStore Classic uses the `Rucklicht.ipa` asset from [Rücklicht’s GitHub Releases](https://github.com/luckydonald/rucklicht/releases). A Classic source entry uses that asset URL as its `downloadURL`.
