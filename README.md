# Gemstone: A Different Path — AMP 3 template (private)

This private repository holds only the AMP 3 template for the Gemstone
dedicated server, so Luke's AMP 3 panel can fetch it as a template source.

- `gemstone.ampspec`: the template (one JSON file, CubeCoders' AMP 3 format).
  It is generated; edit the game repository's
  `tools/amp/gemstone/build_ampspec.py` (and `update.sh`, which it embeds),
  run it, and copy the result here.
- `gemstone-icon.png`: the game's own icon (Designer's icon, 128 px).

Updating: copy the regenerated `gemstone.ampspec` here, commit, push, then
on the panel use Settings > Templates > "Fetch latest templates".

No game code, keys or secrets are ever kept here. The server's download key
is a password setting pasted into the panel by hand.
