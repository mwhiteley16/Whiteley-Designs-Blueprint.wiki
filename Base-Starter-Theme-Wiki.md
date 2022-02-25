# Developer Notes

My Genesis Base Starter Theme is the base for all of my bespoke website builds. It uses git for version control.

As of 2/25/2022 this starter theme has been updated to work with theme.json.

### Required Plugins/Themes

* <a href="https://my.studiopress.com/themes/genesis/" target="_blank">Genesis Framework</a> (theme)
* <a href="https://www.advancedcustomfields.com/pro/" target="_blank">Advanced Custom Fields PRO</a> (plugin)
* <a href="https://github.com/mwhiteley16/Whiteley-Designs-Blueprint/tree/master/plugins/core-functionality" target="_blank">Core Functionality Plugin</a> (plugin)

### File Organization & Code Compiling

I use <a href="https://codekitapp.com/" target="_blank">CodeKit</a> to compile and compress SCSS into minified CSS and JS into combined and minified JS files. You are welcome to use other tools to compile code. Below is the file organization structure for reference.


**File Organization**

<pre>
|- assets/
|  |- css/ ________________________________ # Concatenated and Minified CSS Output Files
|  |- images/ _____________________________ # Theme Images and Icons
|  |- js/
|    |- src/ ______________________________ # Source JavaScript files
|    |- editor-min.js _____________________ # JS for customizing the block editor
|    |- main-js-min.js ____________________ # Contcatenated and Minified Primary JS File
|    |- superfish-args-min.js _____________ # Used to optionally modify superfish menu args
|  |- scss/ _______________________________ # See below for details
|- blocks/
|  |- acf-blocks/
|    |- js _________________________________# JS files for custom ACF blocks
|      ...
|    |- templates __________________________# Template files for custom ACF blocks
|      ...
|  |- blocks-acf.php _______________________# Register ACF blocks & Block Categories
|- inc/
|  |- plugin-acf.php _______________________# ACF Functions
|  |- plugin-facetwp.php ___________________# FacetWP Functions
|  |- plugin-gravityforms.php ______________# Gravity Forms Functions
|  |- theme-genesis.php ____________________# Genesis Functions
|  |- wp-block-editor.php __________________# Block Editor Functions
|  |- wp-core.php __________________________# Core WordPress Functions
|- partials/
|  |- footer.php ________________________ # Footer
|  |- header.php ________________________ # Header
|  |- loop-item.php _____________________ # Main Blog Loop Item
|  |- search-loop-item.php ______________ # Search Results Loop Item
</pre>

**SCSS Structure**

Below is the file organization for the `scss`.

<pre>
| scss/partials/
|-- admin/
|   | _admin-base.scss
|
|-- base/
|   | _buttons.scss       # button styles
|   | _headings.scss      # heading styles
|   ...
|
|-- blocks/
|---- acf/     # acf block styles
|     | _blocks-max-width.scss
|     | _blocks-block-name.scss
|---- core/     # modified core block styles
|     | _blocks-core-buttons.scss
|     | _blocks-core-columns.scss
|     | _blocks-block-name.css
|     ...
|
|  | _blocks-acf.scss             # core ACF block styles
|  | _blocks-base.scss            # base ACF blocks styles, use @import to pull in all partials from /core blocks and /acf blocks folder
|   ...
|
|-- forms/
|   | _forms_base.scss        # base form styles
|   | _forms_gravity.scss     # Gravity Forms styles, import other gravity form partials here
|   ...
|
|-- layouts/     # layout styles
|   | _archives.scss
|   | _flickity.scss
|   ...
|   
|  | _admin.scss           # compiles all partials related to the WordPress admin area
|  | _editor-styles.scss   # compiles all partials specific to the block editor
|  | _main.scss            # compiles all partials for the primary stylesheet
|
</pre>


### Advanced Custom Fields

<a href="https://www.advancedcustomfields.com/pro/" target="_blank">Advanced Custom Fields PRO</a> is heavily integrated into the build process. ACF is used to create custom blocks, options pages, and custom metaboxes. The "Custom Fields" area is disabled via the `wd_acf_show_admin` filter in `/inc/acf.php` ensuring limited access to editing fields. You can show the "Custom Fields" UI by adding appropriate user email addresses to the `$approved_users` array in the file noted above.


### FacetWP

I used <a href="https://facetwp.com/" target="_blank">FacetWP</a> in many of my builds so I've added some helper functions in the `/inc/facetwp.php` file to easily add things like the load more pager to appropriate post types. By default this file is not loaded so if you need to load it be sure to uncomment the proper line in the `functions.php` file.
