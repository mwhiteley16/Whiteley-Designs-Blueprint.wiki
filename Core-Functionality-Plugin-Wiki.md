# Developer Notes

My Core Functionality Plugin is included in all of my bespoke website builds and works in tandem with my <a href="https://github.com/mwhiteley16/genesis-base-child-theme" target="_blank">Genesis Base Child Theme</a>. The plugin handles all non-theme related modifications including custom post types, taxonomies, custom ACF blocks and other non-theme functions.

### File Organization

<pre>
|- acf-json/ _________________________________ # Handles ACF JSON sync
|- lib/
|  |- blocks/
|    |- acf-blocks/
|      |- js/ ________________________________ # Javascript for custom ACF blocks
|        ...
|      |- templates/ __________________________ # PHP Templates for custom ACF blocks
|        ...
|    |- blocks-acf.php _____________________ # Register custom ACF blocks
|    |- block-patterns.php ___________________ # Handles creating custom block patterns
|  |- functionality/
|    |- acf.php ______________________________ # Custom ACF functionality
|  |- post-types/
|    |- post-type-block-areas.php ____________ # Custom "Block Areas" Post Type
|    ...
|  |- taxonomies/
|    ...
</pre>

### ACF Blocks

Register new ACF blocks in `/lib/blocks/blocks-acf.php` and include block template in `/lib/blocks/acf-blocks/templates` and block js in `/lib/blocks/acf-blocks/js`. CSS for blocks should be setup as SASS partials that output to `css-output` file in theme folder.

### Functionality

Includes any non-theme related functionality. Add `require_once` to `core-funtionality.php` for any additional files added.

**Advanced Custom Fields Functionality**

* Add/modify "Theme Options" Page(s)
* Modify what users can view "Custom Fields" in WordPress admin area
* Create custom ACF color palette (when using ACF Color Picker)
* Create custom ACF Radio Color Palette (https://whiteleydesigns.com/create-a-gutenberg-like-color-picker-with-advanced-custom-fields)

### Post Types

Register custom post types in separate files. Add `require_once` to `core-funtionality.php` for any additional files added.

**Included CPTs**

* Block Areas
* News (used as starter template for additional CPTs, not in use by default)

### Taxonomies

Register custom taxonomies in separate files. Add `require_once` to `core-funtionality.php` for any additional files added.

**Included Taxonomies**

* News (used as starter template for additional Taxonomies, not in use by default)