# Lab fork of Samstream

This fork carries small patches on top of upstream releases
(https://github.com/Mrslimon/samstream). Versions are the upstream version plus a
fourth number, so `0.5.0.1` is upstream 0.5.0 with lab patch set 1. (Not
`.postN` or `-lab.N`: Home Assistant's AwesomeVersion sorts those below the
upstream version.) The
`aiosamstream` requirement stays on the upstream PyPI release; every patch here
is in `custom_components/samstream`.

## Patches

| Patch | Why |
|---|---|
| The poll skips the REST app search while local control reports what is on screen (`coordinator.py`, `_ocf_tells_screen`) | From Home or an HDMI input the search asks the TV about every installed app, which stalls its REST server for seconds; other integrations polling the TV read that as off. `_with_ocf` replaced the search's answer with local control's anyway. Test: `test_poll_skips_the_app_search_while_the_tv_reports` |

## Releasing

HACS installs `samstream.zip` from a GitHub release (`zip_release` in
`hacs.json`). Build it from `custom_components/samstream` as
`scripts/build_release.py` does (its version check expects the library version
to match, so it is not run as is), then
`gh release create v<version> samstream.zip -R Ashton210z/samstream`.
GitHub Actions stay off on this fork: upstream's release workflow publishes to PyPI.

Before running tests, clear the test harness's shared folder, which upstream's
logo tests leave files in:
`rm -rf .venv/lib/python3.14/site-packages/pytest_homeassistant_custom_component/testing_config/www/samstream`
