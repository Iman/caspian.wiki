<div dir="ltr">

[English](https://github.com/Iman/caspian/wiki/Releases-and-Maintenance) | [فارسی](https://github.com/Iman/caspian/wiki/Releases-and-Maintenance.fa) | [Русский](https://github.com/Iman/caspian/wiki/Releases-and-Maintenance.ru) | [中文](https://github.com/Iman/caspian/wiki/Releases-and-Maintenance.zh) | [العربية](https://github.com/Iman/caspian/wiki/Releases-and-Maintenance.ar) | [Türkçe](https://github.com/Iman/caspian/wiki/Releases-and-Maintenance.tr) | [اردو](https://github.com/Iman/caspian/wiki/Releases-and-Maintenance.ur)

</div>

# Releases and maintenance



[Caspian wiki](https://github.com/Iman/caspian/wiki/Home)

Use the installation guide for download verification, updates, and available removal procedures. Packaging and release automation remain in the repository.

The v0.2.14 maintenance update adds bounded retries for tunnel test port collisions, regression coverage, and CI actions that run on Node.js 24. See [pull request #12](https://github.com/Iman/caspian/pull/12).

For each version tag, the release workflow runs the build gate, builds the Linux binaries and Windows/macOS installers, and saves them with `SHA256SUMS` in an Actions artifact named `release-<tag>`. The maintainer downloads that bundle, verifies the checksums and version, and uploads all files to a draft release under their own GitHub account before publishing it. Published releases are immutable. Tags with a suffix, such as `v1.2.3-rc.1`, must be published as prereleases and must not replace the latest stable release.



- [release.yml](https://github.com/Iman/caspian/blob/main/.github/workflows/release.yml)
- [package.yml](https://github.com/Iman/caspian/blob/main/.github/workflows/package.yml)



<!-- Caspian guide navigation -->

Caspian guides: [setup and supported protocols](https://github.com/Iman/caspian/wiki/Home) · [SNI spoofing for DPI circumvention: setup and limits](https://github.com/Iman/caspian/wiki/SNI-Spoofing).
