Creating your own plugin in Etherpad Lite is really simple.   You will need some basic Javascript understanding.  This documentation is written for linux users but can be extremely simply transferred over to other operating systems.

# Step 1.
```bash
cd {DIR_WHERE_ETHERPAD_LITE_IS_INSTALLED/plugins-available}
mkdir epp_my_example
cd epp_my_example
npm init
```
You can safely accept all the default settings suggested by npm init

# Step 2.

Edit your plugin config file **package.json**
```bash
nano package.json
```
```javascript
{
  "name": "epp_my_example",  // Your plugin name must begin with epp_  
  "description": "Adds an Apple response on /apples",
  "version": "0.0.1",
  "author": "RedHog (Egil Moeller) <egil.moller@freecode.no>",
  "contributors": ["johnyma22 (John McLear) <john@mclear.co.uk>"],
  "dependencies": {},
  "engines": { "node": ">= 0.4.1 < 0.7.0" }
}
```
# Step 3.

Edit your plugin config file **epp.json**
```bash
nano epp.json
```
```javascript
{
  "parts": [
    {
      "name": "apples",
      "hooks": {
        "expressCreateServer": "epp_my_example/apples:expressCreateServer"
      }
    }
  ]
}
```
# Step 4.
Create your actual plugin Javascript code.
```bash
nano apples.js
```
```javascript
exports.expressCreateServer = function (hook_name, args, cb) {
  args.app.get('/otherpart', function(req, res) {
      res.send("<em>Abra cadabra</em>");
  });
}
```

# Step 5.
Install your plugin:
```bash
npm install epp_my_example
```


# More Reading
A plugin is made up of a number of files.  These files are:
## epp.json
This file registers callback functions (hooks), and indicates the parts of a plugin and the order of execution, you will only need to edit this if your plugin conflicts with other plugins.
## plugin.js
Where the functions that will be called are
## package.json
Where npm dependancies are dictated, the name and description of the plugin is set.


A functions job is to perform a desired task.  Your must then specify which hooks will call a function.  For example, if you write a function called HelloWorld() you must then specify in which hook you wish for this function to be executed.  Hooks are hard coded in Etherpad, [see this reference point] <-- to be done.  Here are the most commonly used hooks..

# Understanding "pre/post"  [Advanced]

Pre/Post defines the order in which parts of a plugin are executed.  This is required to ensure that plugins and their hooks are executed in the correct order.
Pre defines parts that must be excected previously to this part executing.

===={epp_monospace/epp.json}====
```javascript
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
      "pre": ["epp_my_example/somepart", "epp_otherplugin/main"],
      "post": [],
      "hooks": {
        "somehookname": "epp_my_example/otherpart:somehook",
       
        "morehook": "epp_my_example/otherpart:morehook"
      }
    }
  ]
}
```
Each part must exist as a submodule that can be loaded using node.js:s require statement as require("epp_my_example/mypart");

Each hook must exist as a function inside a module that can be loaded with require(); (

For example the hook "epp_my_example/plugin:getSomeToolbarButtons" means the plugin framework will do hook_fn = require("epp_my_example/plugin").getSomeToolbarButtons;