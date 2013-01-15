Admins are able to view available plugins at `<etherpad-lite-instance>/admin/plugins`, which also allows you to install or uninstall plugins. We might (should) add some publicly available list of published plugins...

## manually Installing plugins

    cd etherpad-lite
    npm install ep_<plugin name>

Then restart `etherpad-lite`: it will detect the new plugin and use it.

## manually Uninstalling plugins

    npm uninstall ep_<plugin name>

And restart etherpad lite.