# Developer notes

Paths and commands below are from the repository root.

## Layout

| Path | |
|---|---|
| [`native/jap-waze-on-cluster`](../native/jap-waze-on-cluster) | the tool: the carplay and aapd patches, the map capture for the cluster, the HUD arrows (`hudguide`) |
| [`apps/jap_waze_cluster`](../apps/jap_waze_cluster) | **Waze HUD**, the iDrive app: status, Enable and Disable, Android Auto, Logs, and the choice when another Waze on cluster is installed |
| [`native/cluster-render`](../native/cluster-render) | the shared cluster renderer, kept here to build against; installed from its own source |
| [`release`](../release) | builds the Store catalog |

## Build and test

```sh
make -C native/jap-waze-on-cluster test        # host tests (Node, C++)
make -C native/jap-waze-on-cluster target      # the unit's binary, in Docker
node apps/jap_waze_cluster/tools/test_control.js
node apps/jap_waze_cluster/tools/test_page.js
node release/test/release_test.js
node release/release.js build                  # artifacts and catalog.json in release/out/
```

## License

GPL-3.0-or-later ([`LICENSE`](../LICENSE)), unless a file's SPDX header says
otherwise, derived from
[robertnisipeanu/idrive-apps](https://github.com/robertnisipeanu/idrive-apps)
([`NOTICE`](../NOTICE) lists the changes). cluster-render's `include/`,
`client/`, `kit/`, `js/cluster_render_client.js` and `PROTOCOL.md` are
MPL-2.0 ([`LICENSES/MPL-2.0.txt`](../LICENSES/MPL-2.0.txt)); third-party files
keep their own licenses (the RAMSES and vsomeip interfaces, MPL-2.0; the
Intel Media SDK headers, MIT; Project Nayuki's QR code generator, MIT).
