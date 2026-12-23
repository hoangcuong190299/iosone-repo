# iOS One Manager — Sileo Repo

Add the following source in Sileo:

```text
https://hoangcuong190299.github.io/iosone-repo/
```

ioscpy 0.1.7 (com.ioscpy.device), for jailbroken iOS 14+.
Rootless (iphoneos-arm64) and rootful (iphoneos-arm) packages are available.

The packages were built using Theos on macOS and validated for archive metadata, both arm64 and versioned arm64e Mach-O slices, code-signature load commands and SHA-256 checksums. No physical-device compatibility test has yet been performed. Trial on one compatible device first. For HEVC, iOS One Manager V3.4.6 also requires the corresponding new Windows native decoder runtime.

This flat APT repository is unsigned and served over HTTPS.
See [LICENSE](LICENSE) for the upstream MIT license.

**Current stable version: 0.1.7.** The 0.1.8 packages are archived but excluded from the package index. Devices already on 0.1.8 must explicitly downgrade to 0.1.7; refreshing the source does not downgrade automatically.
