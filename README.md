# magpie-orca-patch

Automated GitHub Actions builder that tracks the latest [`yetone/magpie`](https://github.com/yetone/magpie) release, applies the community fix for [yetone/magpie#9420](https://github.com/yetone/magpie/issues/9420) (Orca `agy-sessions` discovery), runs `TestOrcaAgy`, and publishes a Windows `amd64` build with SHA-256 checksums.

Once upstream `yetone/magpie` merges `#9420`, the workflow publishes an `upstream-merged` marker (`meta.json` with `"merged": true`) so the local updater script automatically switches back to official signed releases from `yetone/magpie-releases`.

## Credits
- Upstream: [`yetone/magpie`](https://github.com/yetone/magpie) (MIT License)
- Patch `#9420`: [`Robinson28years/magpie@c2b7b38531f4`](https://github.com/Robinson28years/magpie/commit/c2b7b38531f4b0c350d85fa08d064ac5aa412247) & `@Eason412`
