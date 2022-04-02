Admins are able to view available plugins at `<etherpad-instance>/admin/plugins`, which also allows you to install or uninstall plugins. For a list of available plugins, see the [Plugins site](https://static.etherpad.org).

## Installing Plugins with Admin Interface

1. Enable Admin interface (edit settings.json)
1. Login in to admin interface (yourpad.com/admin)
1. Use admin interface ``http://youretherpad/admin/plugins``

[Video (YouTube)](https://www.youtube.com/watch?v=l98muZoK-2c)

## Manually Installing plugins

```sh
cd /path/to/etherpad-lite
# The `--no-save` and `--legacy-peer-deps` arguments are necessary to work
# around npm quirks.
npm install --no-save --legacy-peer-deps ep_$plugin_name
```

Then restart Etherpad: it will detect the new plugin and use it.

## Manually Uninstalling plugins

    npm uninstall ep_<plugin name>

And restart Etherpad