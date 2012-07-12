# Don't delete this!

# What is a plugin?
Etherpad-Lite allows you to extend its functionality with plugins. A plugin registers functions for certain API hooks (thus certain features of etherpad-lite) to add its own functionality to these.

**Tip:** *If you don't want to copy and paste all these files, you can clone the ep_base repository* 
`git clone git@github.com:niklasfi/ep_base`

Replace all CAPITALIZED names with whatever you want.

## Folder structure
A basic plugin has the following folder structure:
```
ep_PLUGINNAME/
 + ep.json
 + package.json
 + YOURFILE.js
```
However, a more advanced plugin should follow this folder structure:
```
ep_PLUGINNAME/
 | static/
   | js/
   | css/
   | image/
 | templates/
 + ep.json
 + package.json
```
If your plugin includes client-side hooks, put them in `static/js/`. If you're adding in CSS or image files, you should put those files in `css/ `and `image/`, respectively.

If your plugin adds or modifies the front end HTML (e.g., adding buttons or changing their functions), you should put the necessary HTML code for such operations in `templates/`, in files of type ".ejs", since Etherpad-Lite uses [EJS](https://github.com/visionmedia/ejs) for HTML templating.

A Standard directory structure like this makes it easier to navigate through your code. That said, please note, that none of this is required; you could just as easily put all your files in the root directory of your plugin. (But I recommend using the above approach.)

### ep.json
This file registers callback functions (hooks), indicates the parts of a plugin and the order of execution. Hooks are events for certain processes in Etherpad Lite; a documentation of all available hooks can be found [here](https://github.com/Pita/etherpad-lite/wiki/Plugin-API-Hooks).
```json
{
  "parts": [
    {
      "name": "PLUGINNAME",
      "hooks": {
        "authorize" : "ep_PLUGINNAME/YOURFILE:FUNCTIONNAME1",
        "authenticate": "ep_PLUGINNAME/YOURFILE:FUNCTIONNAME2",
        "expressCreateServer": "ep_PLUGINNAME/YOURFILE:FUNCTIONNAME3"
      }
    }
  ]
}
```

You can omit the `FUNCTIONNAME` part, if the function to register has got the same name as the hook. So `"authorize" : "ep_PLGUINNAME/YOURFILE"` will call the function `exports.authorize` in `ep_PLUGINRNAME/YOURFILE`

## package.json
This must be an ordinary npm [package file](http://npmjs.org/doc/json.html), describing the name , version number, author, dependencies, etc. of your plugin. Additionally, it allows you to publish your plugin in the npm registry.
```json
{
  "name": "ep_PLUGINNAME",
  "version": "0.0.1",
  "description": "DESCRIPTION",
  "author": "USERNAME (REAL NAME) <MAIL@EXAMPLE.COM>",
  "contributors": [],
  "dependencies": {"MODULE": "0.3.20"},
  "engines": { "node": ">= 0.6.0"}
}
```

## YOURFILE.js
A normal javascript file exporting the functions, that you want to register for their corresponding API hooks.
```javascript
exports.FUNCTIONNAME1 = function(req, res, next, ressource){
  // ...
}

exports.FUNCTIONNAME2 = function(req, res, next, username, password){
 // ...
}

exports.FUNCTIONNAME3 = function(hook_name, args,cb){
 // ...
}
```

## Installation
To install your plugin, run the following in your etherpad-lite folder:
```
npm install PATH/TO/YOUR/PLUGIN
```