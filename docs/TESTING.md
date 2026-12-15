# 1.8.3 verification

[PR #52](https://github.com/ayr1k/amber-launcher/pull/52) verified launch preparation on one Windows PC using the files from three installed Fabric instances. The median time to start a test JVM fell from 2.59 to 0.80 seconds for 1.20.1, from 2.66 to 0.72 seconds for 1.21.4, and from 3.26 to 0.88 seconds for 26.3. The benchmark ends at Java process creation. Minecraft main-menu loading time was outside the measurement.

Regression checks covered missing files, same-size corruption, cancellation and external libraries. The [release page](https://github.com/ayr1k/AmberE/releases/tag/v1.8.3-windows-linux) links to protected acceptance for the published installers.

# 1.8.2 verification

[PR #50](https://github.com/ayr1k/amber-launcher/pull/50) verified recovery after a native Windows file lock was released. A launch regression using isolated instance data and a test child process also verified that a persistent write denial preserves the configuration and successful launch result. The [release page](https://github.com/ayr1k/AmberE/releases/tag/v1.8.2-windows-linux) links to protected acceptance for the published installers.

# Testing

[简体中文](zh-CN/TESTING.md)

See [release validation](../prototype/RELEASE-ACCEPTANCE.md). Run `pnpm test`, `pnpm build`, `pnpm test:sites`, `pnpm release:check` and `pnpm desktop:smoke` in this repository. Microsoft tests are shared-core mock regression coverage; AmberE exposes no Microsoft sign-in. Live third-party providers require separate acceptance.

## 1.8.1 release verification

The two editions passed native Windows x64 and Ubuntu 24.04 x64 acceptance in the same protected run. With AMBER services unavailable and no user-supplied key, each installed launcher searched CurseForge, installed the official AppleSkin file for NeoForge 1.21.1, verified it and retained the enabled state after restart. Ubuntu also passed fresh install, startup and system keyring checks, plus preservation of test data during an upgrade. The upgrade fixture repackaged the verified 1.7.12 program and package metadata for dpkg. The release did not exercise every distribution, game version or account setup.

[Protected build and acceptance](https://github.com/ayr1k/amber-launcher/actions/runs/47609065261)
