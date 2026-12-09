Less grind. More factory.

Version 1.0.12 lets inserters and loaders load the platform hub through any
connected cargo bay. Loading and unloading work along an unbroken bay chain
without a distance limit. Planetary cargo bays remain unloading-only.

This enables insertion through the existing native inventory proxy; it adds
no runtime scripts or scripted item transfers.

Reviewed Factorio changes since 2.1.24 through 2.1.27. The existing fixed
legendary values still match, so no stat changes were needed. CI covers
2.1.24, current stable 2.1.25 and experimental 2.1.27; release archives are
tested on 2.1.25 stable against unmodified Space Age and legendary references.

Requires Factorio 2.1.24+ within the 2.1 series and Space Age. Intended for new
games; disable Quality.

See the attached QA report and SHA-256.

[Gameplay details](https://github.com/DanielSolyom/factorio-light/blob/main/PORTAL.md)
