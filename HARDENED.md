# i2pd-hardened for Android

This repository's `hardened` branch is the PurpleI2P i2pd Android app 3.0.0 built with
the [i2pd-hardened](https://github.com/kidulinim/i2pd-hardened) core: i2pd 3.0.0.1 with
security and robustness fixes. It is not affiliated with or endorsed by the PurpleI2P
project.

| | |
|---|---|
| Upstream base | `PurpleI2P/i2pd-android` tag 3.0.0, see `.hardened/upstream-base` |
| Core | submodule `binary/jni/i2pd` → `kidulinim/i2pd-hardened`, branch `hardened` |
| Application id | `io.github.kidulinim.i2pd.hardened` (installs next to the PurpleI2P app) |
| Name on the phone | i2pd Hardened |
| ABI | arm64-v8a only (64-bit ARM phones) |
| Signed | with the repository owner's key, certificate SHA-256 `65201073a14787c5738f83385ee2041aeccbcaf5409220dc53dc7f8cdc617fab` (also in `.hardened/signing-cert.sha256` and in every release) |

The fixes are listed in the core's
[HARDENED.md](https://github.com/kidulinim/i2pd-hardened/blob/hardened/HARDENED.md).
The app itself is unchanged apart from the id, the name, the ABI and the source link
in Settings → About.

## Install

Download the APK from [Releases](https://github.com/kidulinim/i2pd-hardened-android/releases),
compare its SHA-256 with `SHA256SUMS` and, before the first install, the signing
certificate with the one in the release notes (`apksigner verify --print-certs`).
Later updates install over it only if they are signed with the same key.

## Moving from the PurpleI2P app (F-Droid or GitHub)

The two apps have different ids, so the new one starts empty. The app's own backup moves
the configuration (i2pd.conf, tunnels.conf, tunnels.d), the router identity, the tunnel
and destination keys (your .b32 addresses stay the same) and the address book:

1. In the old app: Settings → Data → Storage → Create backup. Save the ZIP somewhere you
   can reach (Downloads). The defaults are the right categories.
2. Stop the router in the old app.
3. Install i2pd Hardened and open it.
4. Settings → Data → Storage → Restore from backup, pick the ZIP. If the router is
   running, the app stops it for the restore and starts it again.
5. Start the router in i2pd Hardened and check your tunnels.
6. Uninstall the old app. Do not run both routers at the same time: they would
   use the same ports and the same router identity.

## CI

Every run of `hardened.yml` is recorded on the `ci-evidence` branch: the full log of
each job, its steps and the checked markers
([.hardened/evidence-markers](.hardened/evidence-markers)), with an index in
`STATUS.md`. A run is green only when that record is valid.

## Updates

How this build is kept up to date with PurpleI2P's app and the core: [MAINTAINING.md](MAINTAINING.md).

New releases follow PurpleI2P's app releases and the core's releases. The weekly
`upstream check` workflow opens an issue when either moves.

## License

BSD 3-Clause, as upstream: see [LICENSE](LICENSE). Copyright of the original code stays
with its authors.
