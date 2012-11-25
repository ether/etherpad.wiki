Start your Etherpad lite with /admin (or /admin/plugins ). Browse through the list you see there. Install or deinstall be following the instructions on the page.

### The following list is neither up to date nor comprehensive
* [ep_authornames](https://github.com/etinquis/etherpad-plugins)
* [ep_copypad](https://github.com/redhog/ep_copypad)
* ep_disable_change_author_name
* [ep_fileupload](https://github.com/redhog/ep_fileupload)
* [ep_syntaxhighlighting](https://github.com/etinquis/etherpad-plugins) (of program source code etc.)
* [ep_imageconvert](https://github.com/redhog/ep_imageconvert)
* [ep_sketchspace](https://github.com/redhog/ep_sketchspace)
* [ep_headings](https://github.com/fourplusone/etherpad-plugins) (formatting, like h1, h2 etc)
* [ep_infopanel](https://github.com/marcelklehr/ep_infopanel)
* ep_invite_via_email
* ep_tokbox
* ep_twitter_links
* [ep_linkify](https://github.com/fourplusone/etherpad-plugins)
* [ep_speechinput](https://github.com/edy-b/ep_speechinput)
* [ep_latexexport](https://github.com/edy-b/ep_latexexport) (supports ep_headings)
* [ep_tables](https://github.com/gedion/ep_tables) (Table support)
* [ep_element](https://github.com/gkz/ep_element) - adds the ability to set output tag and attributes

## Installing plugins

    cd etherpad-lite
    npm install ep_*name*

Then restart `etherpad-lite`: it will detect the new plugin and use it.

## To remove a plugin

    npm uninstall ep_*name*

And restart `etherpad-lite`.