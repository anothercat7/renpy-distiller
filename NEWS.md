# Ren'Py Distiller Release Notes

## renpy-distiller v0.3.0

- The `renpy-distiller` command now recursively searches for games nested
  within multiple layers of directories.

- Path properties of analyzer objects should be treated as opaque and
  passed to `str()` when a string is needed.

- Python 3.11 or later is now required.

## renpy-distiller v0.2.0

- Operating on zipped games and SDKs is now supported.

- Several names in the API were changed from "analizer" (incorrect
  spelling) to "analyzer" (correct spelling).

- Documentation can now be found in the `doc/` directory.
