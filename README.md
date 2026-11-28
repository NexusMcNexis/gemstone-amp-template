# Gemstone: A Different Path — AMP 3 template (private)

This private repository holds only the AMP 3 template for the Gemstone
dedicated server, so Luke's AMP 3 panel can fetch it as a template source.

- `gemstone.ampspec`: the template (one JSON file, CubeCoders' AMP 3 format).
  It is generated; edit the game repository's
  `tools/amp/gemstone/build_ampspec.py` (and `update.sh`, which it embeds),
  run it, and copy the result here.
- `gemstone-icon.png`: the game's own icon (Designer's Steam grid icon, 256 px).
- `images/steam_capsule_wide.png`: Steam library wide capsule (920x430). The template's
  DisplayImageSource points at this file's raw GitHub URL. AMP 3's url: source uses
  that one image for the banner, hero and icon slots; the wide capsule matches the
  460x215 card aspect, so it is no longer a stretched 128 px icon.
- `images/steam_hero.png`: Steam library hero (1920x620), kept in the repo. AMP 3
  only loads a separate hero image for steam: sources, which need a Steam app ID.

Updating: copy the regenerated `gemstone.ampspec` here, commit, push, then
on the panel use Settings > Templates > "Fetch latest templates".

No game code, keys or secrets are ever kept here. The server's download key
is a password setting pasted into the panel by hand.
