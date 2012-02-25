This example plugin is called **my_example**

  cd {DIR_WHERE_ETHERPAD_LITE_IS_INSTALLED/plugins-available}
  mkdir epp_my_example
  cd epp_my_example
  npm init

You can safely accept all the default settings suggested by npm init

Edit your plugin config file **epp.json**
_nano epp.json_
{
  "parts": [
    {
      "name": "toolbar_icons",
      "pre": ["epp_default_icons/icons"],
      "post": [],
      "hooks": {
        "onCreateIcons": "epp_my_example/toolbar_icons:add_my_icons",
      }
    }
  ]
}

Install your plugin:
_npm install epp_my_example_

Your plugin name must begin with epp_  

A plugin is made up of a number of files.  These files are:
## epp.json
This file registers callback functions (hooks), and indicates the parts of a plugin and the order of execution, you will only need to edit this if your plugin conflicts with other plugins.
## plugin.js
Where the functions that will be called are
## package.json
Where npm dependancies are dictated, the name and description of the plugin is set.

===={epp_monospace/package.json}====
{
  "name": "monospace-toolbar-button",
  "description": "Adds a Monospace toolbar button",
  "version": "0.0.1",
  "author": "RedHog (Egil Moeller) <egil.moller@freecode.no>",
  "contributors": ["johnyma22 (John McLear) <john@mclear.co.uk>"],
  "dependencies": {},
  "engines": { "node": ">= 0.4.1 < 0.7.0" }
}

Registering hooks
Functions reside in plugin.js

A functions job is to perform a desired task.  Your must then specify which hooks will call a function.  For example, if you write a function called HelloWorld() you must then specify in which hook you wish for this function to be executed.  Hooks are hard coded in Etherpad, [see this reference point] <-- to be done.  Here are the most commonly used hooks..

/* THIS IS VERY MUCH A BRAIN DUMP ONLY */
    ===={epp_monospace/plugin.js}====
    export.getSomeToolbarButtons(hook_name, args, callback){
      return callback([
        "<a onClick="changeToMonospace();return false;">Change to monospace</a>",
        "<a href='http://somewhereelse.com'>Otherwhere</a>"
      ]);
    }
    export.pageHeadJs(hook_name, args, callback){
      return cb(["require('epp_monospace/static/monospacify');"]);
    }
    

Understanding "pre/post"  [Advanced]

Pre/Post defines the order in which parts of a plugin are executed.  This is required to ensure that plugins and their hooks are executed in the correct order.
Pre defines parts that must be excected previously to this part executing.

===={epp_monospace/epp.json}====
{
  "parts": [
    { /* You need at least one part like this */
      "name": "plugin",
      "pre": [],
      "post": ["epp_onemoreplugin/partone"]
      "hooks": {
        "toolbarButtons": "epp_monospace/plugin:getSomeToolbarButtons",
        "changeToMonospace": "epp_monospace/plugin:getSomePopups",
 }
        },
    { /* You can add as many parts as you want here... This is not required but it's in for reference purpose */
      "name": "otherpart",
      "pre": ["epp_mypackage/somepart", "epp_otherplugin/main"],
      "post": [],
      "hooks": {
        "somehookname": "epp_mypackage/otherpart:somehook",
       
        "morehook": "epp_mypackage/otherpart:morehook"
      }
    }
  ]
}

Each part must exist as a submodule that can be loaded using node.js:s require statement as require("epp_mypackage/mypart");
Each hook must exist as a function inside a module that can be loaded with require(); (
    
    
    
For example the hook "epp_mypackage/plugin:getSomeToolbarButtons" means the plugin framework will do hook_fn = require("epp_mypackage/plugin").getSomeToolbarButtons;
