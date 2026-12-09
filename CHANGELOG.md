# 2.1.0

**9th December 2026**

#### Feature

- Add gutter to sprite files (#7)

#### Fix

- Add content hash to SVG spritemap filenames (#5)

# 2.0.0

**19th October 2026**

#### Feature

- [BREAKING] Change sprite lookup path (#2)

# 1.1.1

**14th October 2026**

#### Fix

- Only create a spritemap for sites with SVGs in `Resources/Private/Sprite`

# 1.1.0

**23rd September 2026**

#### Feature

- Allow dynamic site finding for sprites - uses `ViteEntrypoints.json`
- Add `@` alias for `app/sites`

#### Fix

- Process SVGs with decimal pixels
- Allow CSS imports accross local files
- Replace deprecated includePaths
- Add empty `build.rollupOptions.input` to allow mutliple `isEntry` files

#### Refactor

- Extract sprite functionality to it's own module

# 1.0.0

**1st June 2026**

#### Feature

- Initial release
