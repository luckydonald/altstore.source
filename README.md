# Rücklicht AltStore feeds

- [Classic](https://luckydonald.github.io/altstore.source/classic.json) offers the unsigned `Rucklicht.ipa` from [Rücklicht’s GitHub Releases](https://github.com/luckydonald/rucklicht/releases).
- [PAL](https://luckydonald.github.io/altstore.source/pal.json) offers the approved Alternative Distribution Package (ADP) after Apple Notarization.

The [Rücklicht release workflow](https://github.com/luckydonald/rucklicht/blob/mane/docs/distribution.md) updates both feeds. The app’s bundle ID is `luckylucy.ruecklicht.ios`. Its PAL marketplace ID is `6840854640`.

GitHub Pages publishes the repository root from `mane`. PAL entries point to `adp/<version>-<build>/manifest.json` on that site. Preserve the directory layout and every byte of each published ADP, including `manifest.json`, `signature`, and all IPA variants. Keep older package paths available for devices that need them. [AltStore package hosting](https://faq.altstore.io/developers/distribute-with-altstore-pal)
