### v3.2.0

* **New config directives**
    * GSNOVERCHECK - Disable persistant header version checking
    * GSTIMEZONE - Timezone string for server default timezone
    * GSNOSITEMAP - Disable sitemap generation
    * GSSTYLE - Set an alternative style, eg. GSSTYLEWIDE
    * GSDEBUGINSTALL - Debugging, Prevent removal of install files for debugging installs
    * GSSUPPRESSERRORS - reproduce previous GS beahvior ragarding php error supression
* Added Flush Cache link to settings to clear all caches
* Sorted list now sort using natural sort, fixes file01,file10,file2
* New plugin toggle handling, and speed improvements.
* Generate missing thumbnails preview visits, useful for ftped files
* Style changes to CkEditor, all editors should inherit GS styles now, some border fixes
* Codemirror style changes, better programming fonts, lineheight, alignments fixes
* Removed image link borders in emails
* Added utf-8 meta to cardinal theme
* Menu items now contain class "active" in addition to current, more standardized for frameworks.
* GS css compression fixes
* Added Fluid Fullwidth admin style via `define('GSSTYLE',GSSTYLEWIDE)`
* Debug Mode Link now points to wiki debugging section
* JQuery-ui is now loaded on all backend pages, not just when used
* Profile settings now contain field for setting a display name for the user.
* Plugins that need update are now styled more visibly'
* Plugin tabs and sidemenus contain classes to style them, plugin_tab and plugin_sb respectively
* **IMPORTANT CHANGES**
    * admin css definitions moved from style.phg to css.php include, problematic if users changed style.php
    * GS used to force php error suppression, GS will no longer do this unless GSSUPPRESSERRORS is set.



