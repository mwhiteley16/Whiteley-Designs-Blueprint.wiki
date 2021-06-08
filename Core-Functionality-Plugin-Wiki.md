# Developer Notes

My Core Functionality Plugin is included in all of my bespoke website builds and works in tandem with my <a href="https://github.com/mwhiteley16/Whiteley-Designs-Blueprint/tree/master/themes/genesis-base-child-theme" target="_blank">Genesis Base Child Theme</a>. The plugin handles all non-theme related modifications including custom post types, taxonomies and other non-theme functions.

### File Organization

<pre>
|- acf-json/ _________________________________ # Handles ACF JSON sync
|- lib/
|  |- post-types/
|    |- post-type-block-areas.php ____________ # Custom "Block Areas" Post Type
|    ...
|  |- taxonomies/
|    ...
</pre>

### Functionality

Includes any non-theme related functionality. Add `require_once` to `core-funtionality.php` for any additional files added.

### Post Types

Register custom post types in separate files. Add `require_once` to `core-funtionality.php` for any additional files added.

**Included CPTs**

* Block Areas
* News (used as starter template for additional CPTs, not in use by default)

### Taxonomies

Register custom taxonomies in separate files. Add `require_once` to `core-funtionality.php` for any additional files added.

**Included Taxonomies**

* News (used as starter template for additional Taxonomies, not in use by default)