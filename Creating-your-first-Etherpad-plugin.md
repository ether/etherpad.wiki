Make NPM ( http://npmjs.org ) package with usual requirements
Let's say your plugin name is my_example
# cd {DIR_WHERE_ETHERPAD_LITE_IS_INSTALLED}
# mkdir pluginomatic_my_example
# cd pluginomatic_my_example
# npm init
you can safely accept all the default settings suggested by npm init
create a pluginomatic.json file and paste following contents:
# touch pluginomatic.json
{
  "parts": [
    {
      "name": "toolbar_icons",
      "pre": ["pluginomatic_default_icons/icons"],
      "post": [],
      "hooks": {
        "onCreateIcons": "pluginomatic_my_example/toolbar_icons:add_my_icons",
      }
    }
  ]
}
run 
# npm install pluginomatic_my_example 


plugin name must begin with pluginomatic_  (this needs changing at some point)
also a file called pluginomatic.json exists, this file 

A plugin is made up X parts.
These are parts are: 

pluginomatic.json // This file registers callback functions (hooks), and indicates the parts of a plugin and the order of execution, you will only need to edit this if your plugin conflicts with other plugins.
plugin.js // Where the functions that will be called are
package.json // Where npm dependancies are dictated, the name and description of the plugin is set.

// note for john, hooks are what get passed to require so basically a URI but w/ out the .js 

Understanding "plugin settings"
File is package.json

===={pluginomatic_monospace/package.json}====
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
Functions existing in plugin.js.  A functions job is to perform a desired task.  Your must then specify which hooks will call a function.  For example, if you write a function called HelloWorld() you must then specify in which hook you wish for this function to be executed.  Hooks are hard coded in Etherpad Lites code base, [see this reference point] <-- to be done.  Here are the most commonly used hooks..


/* THIS IS VERY MUCH A BRAIN DUMP ONLY */
    ===={pluginomatic_monospace/plugin.js}====
    export.getSomeToolbarButtons(hook_name, args, callback){
      return callback([
        "<a onClick="changeToMonospace();return false;">Change to monospace</a>",
        "<a href='http://somewhereelse.com'>Otherwhere</a>"
      ]);
    }
    export.pageHeadJs(hook_name, args, callback){
      return cb(["require('pluginomatic_monospace/static/monospacify');"]);
    }
    

Understanding "pre/post"  [Advanced]

Pre/Post defines the order in which parts of a plugin are executed.  This is required to ensure that plugins and their hooks are executed in the correct order.
Pre defines parts that must be excected previously to this part executing.

===={pluginomatic_monospace/pluginomatic.json}====
{
  "parts": [
    { /* You need at least one part like this */
      "name": "plugin",
      "pre": [],
      "post": ["pluginomatic_onemoreplugin/partone"]
      "hooks": {
        "toolbarButtons": "pluginomatic_monospace/plugin:getSomeToolbarButtons",
        "changeToMonospace": "pluginomatic_monospace/plugin:getSomePopups",
 }
        },
    { /* You can add as many parts as you want here... This is not required but it's in for reference purpose */
      "name": "otherpart",
      "pre": ["pluginomatic_mypackage/somepart", "pluginomatic_otherplugin/main"],
      "post": [],
      "hooks": {
        "somehookname": "pluginomatic_mypackage/otherpart:somehook",
       
        "morehook": "pluginomatic_mypackage/otherpart:morehook"
      }
    }
  ]
}

Each part must exist as a submodule that can be loaded using node.js:s require statement as require("pluginomatic_mypackage/mypart");
Each hook must exist as a function inside a module that can be loaded with require(); (
    
    
    
For example the hook "pluginomatic_mypackage/plugin:getSomeToolbarButtons" means the plugin framework will do hook_fn = require("pluginomatic_mypackage/plugin").getSomeToolbarButtons;
