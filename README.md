# gridapi

This repository has been split up. Each power-market data source now has its own Rust client in its own repository, so you can install, pin and follow only the one you use.

| Source | Repository | Old crate here |
| --- | --- | --- |
| ERCOT | [ercot-rs](https://github.com/davidawad/ercot-rs) | `gridapi-ercot` |
| PJM | [pjm-rs](https://github.com/davidawad/pjm-rs) | `gridapi-pjm` |
| CAISO | [caiso-rs](https://github.com/davidawad/caiso-rs) | `gridapi-caiso` |
| NYISO | [nyiso-rs](https://github.com/davidawad/nyiso-rs) | `gridapi-nyiso` |
| ISO New England | [isone-rs](https://github.com/davidawad/isone-rs) | `gridapi-isone` |
| MISO | [miso-rs](https://github.com/davidawad/miso-rs) | `gridapi-miso` |
| SPP | [spp-rs](https://github.com/davidawad/spp-rs) | `gridapi-spp` |
| IESO (Ontario) | [ieso-rs](https://github.com/davidawad/ieso-rs) | `gridapi-ieso` |
| AESO (Alberta) | [aeso-rs](https://github.com/davidawad/aeso-rs) | `gridapi-aeso` |
| EIA | [eia-rs](https://github.com/davidawad/eia-rs) | `gridapi-eia` |
| Grid Status | [gridstatus-rs](https://github.com/davidawad/gridstatus-rs) | `gridapi-gridstatus` |

## Moving over

Change the dependency and the crate name. For NYISO:

```toml
# before
gridapi-nyiso = { git = "https://github.com/davidawad/gridapi", package = "gridapi-nyiso" }

# after
nyiso = { git = "https://github.com/davidawad/nyiso-rs" }
```

Then replace `gridapi_nyiso::` with `nyiso::` in your code.

The code here still builds and existing git dependencies on it keep working, but it is archived and gets no further fixes.

GPL-3.0-or-later; see [LICENSE](LICENSE). These are unofficial clients, not affiliated with any of the grid operators or agencies above.
