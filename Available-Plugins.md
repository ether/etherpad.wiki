Admins are able to view available plugins at `<etherpad-lite-instance>/admin/plugins`, which also allows you to install or uninstall plugins. We might (should) add some publicly available list of published plugins...

## Installing Plugins with Admin Interface

1) Enable Admin interface (edit settings.json)

2) Login in to admin interface (yourpad.com/admin)

3) Use admin interface

Video: [https://www.youtube.com/watch?v=l98muZoK-2c&list=UUdbzIfrpmzGCJ2j1LjqW9Gw&index=1](https://www.youtube.com/watch?v=l98muZoK-2c&list=UUdbzIfrpmzGCJ2j1LjqW9Gw&index=1)

Note if you are running on a VM with limited RAM you maybe unable to use the admin interface to list plugins, the is [a likely obsolete list](Plugin,-a-list) available and you can install them manually as shown below.

## manually Installing plugins

    cd etherpad-lite
    npm install ep_<plugin name>

Then restart `etherpad-lite`: it will detect the new plugin and use it.

## manually Uninstalling plugins

    npm uninstall ep_<plugin name>

And restart etherpad lite.