Optimizing Etherpad is easy.

1. Update Etherpad to the latest version.

1. Open your settings.json file

  1. Set ``maxAge`` to a LARGE value such as ``99999999``
  1. Set ``minify`` to true

1. If you don't use any custom CSS/JS install the ``ep_disable_custom_scripts_and_styles`` plugin.

1. If your database is still "DirtyDB", upgrade to a real database and read your console warnings!

1. If you run MySQL, switch your database to use MyISAM instead of InnoDB.  https://github.com/ether/etherpad-lite/wiki/Converting-from-InnoDB-to-MyISAM

1. If you have a lot of plugins installed, reflect on why you need so many..

1. Your plugin functionality might not require a plugin, for example always showing chat doesn't require a plugin, you can use a parameter in your URL to do this.  See: https://github.com/ether/etherpad-lite/wiki/Embed-Parameters