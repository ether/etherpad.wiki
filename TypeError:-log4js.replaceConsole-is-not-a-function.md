I tried to install etherpad-lite following the description.
After it several installations are missing.
So i needed

apt-get install npm
npm install log4js
npm install async
npm install measured

After this the start of the server fails with

# nodejs src/node/server.js
/srv/etherpad-lite/src/node/server.js:29
log4js.replaceConsole();
       ^

TypeError: log4js.replaceConsole is not a function
    at Object.<anonymous> (/srv/etherpad-lite/src/node/server.js:29:8)
    at Module._compile (module.js:652:30)
    at Object.Module._extensions..js (module.js:663:10)
    at Module.load (module.js:565:32)
    at tryModuleLoad (module.js:505:12)
    at Function.Module._load (module.js:497:3)
    at Function.Module.runMain (module.js:693:10)
    at startup (bootstrap_node.js:188:16)
    at bootstrap_node.js:609:3

How this can be fixed?