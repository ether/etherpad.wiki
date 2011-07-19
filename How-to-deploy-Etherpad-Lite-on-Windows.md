# Running Etherpad-Lite on Windows

Here is a how-to for installing Etherpad-Lite on Windows. This instructions are only temporary until a there is a proper windows support of node.js and npm. Once the support is official, we will provide much easier instructions

Since there is no native npm support on windows, modules are delivered manually via a zip download.  I obtained node_modules from a working linux install of etherpad-lite.  Future support for npm on windows should remove this requirement.

Additionally, since [node.js does not yet support child_process in windows](https://github.com/joyent/node/issues/1340), a match to minify.js is required to remove the use of gzip.  gzip requires child_process.

run.sh (used in linux installs of Etherpad-Lite) typically downloads JQuery automatically before each run.  Since we do not use run.sh in this how-to, we must download it manually and deliver it to the static/js folder as explained below.

## Required Files
* Download MySQL
* [Download Node.js for Windows](http://nodejs.org/#download)
* [Download Etherpad-Lite](https://github.com/Pita/etherpad-lite)
* [Download JQuery](http://docs.jquery.com/Downloading_jQuery)
* [Download node_modules](http://pitapoison.de/node_modules.zip) (daily build)
* [Download minify.js](https://gist.github.com/1090736)

## Install Software
* Install MySQL
* Extract Etherpad-Lite to c:\Etherpad-Lite
* Copy node.exe to c:\Etherpad-Lite\node
* Copy JQuery to c:\Etherpad-Lite\static\js\jquery.min.js
* Copy minify.js to c:\Etherpad-Lite\node\minify.js
* Copy node_modules to c:\Etherpad-Lite\node_modules
* Copy c:\Etherpad-Lite\settings.json.template to c:\Etherpad-Lite\settings.json

## Configure Database
Run the following commands to configure the database.  

* Connect to mysql by opening a command prompt and typing the following:

`mysql -u root -p`

* Once logged in, issue the following command to create the database:

`create database store;`

* Grant permissions to a new database account.  Replace <user> and <password> with your own values.

`grant all privileges on 'store'.* to '<user>'@'localhost' identified by '<password>';`

`exit`

## Configure Etherpad-Lite

* Edit settings.json and add your database settings for mysql.

## Start the Server
* Start Etherpad with: 

` cd c:\Etherpad-Lite\node
  node.exe server.js
`

