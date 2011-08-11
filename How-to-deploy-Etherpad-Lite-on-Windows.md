# Running Etherpad-Lite on Windows

Here is a how-to for installing Etherpad-Lite on Windows. These instructions are only temporary until a there is proper windows support of node.js and npm.  Once the support is official, installation will be simplified.

Since there is no native npm support on windows, modules are delivered manually via a zip download.  I obtained node_modules from a working linux install of etherpad-lite.  Future support for npm on windows should remove this requirement.

gzip support isn't fully implemented for windows so we need to disable it in settings.json.

run.sh (used in linux installs of Etherpad-Lite) typically downloads JQuery automatically before each run.  Since we do not use run.sh in this how-to, we must download it manually and deliver it to the static/js folder as explained below.

## Required Files
* Download MySQL
* [Download Node.js for Windows](http://nodejs.org/#download)
* [Download Etherpad-Lite](https://github.com/Pita/etherpad-lite)
* [Download JQuery](http://docs.jquery.com/Downloading_jQuery)
* [Download node_modules](http://pitapoison.de/node_modules.zip) (daily build)

## Install Software
* Install MySQL
* Extract Etherpad-Lite to c:\Etherpad-Lite
* Extract the modules contained in the modules folder /tmp/datebla to c:\Etherpad-Lite\node_modules, for example the joose folder should be in c:\Etherpad-Lite\node_modules
* Copy node.exe to c:\Etherpad-Lite\node
* Copy JQuery to c:\Etherpad-Lite\static\js\jquery.min.js
* Copy node_modules to c:\Etherpad-Lite\node_modules


## Configure Database
Run the following commands to configure the database.  

* Connect to mysql by opening a command prompt and typing the following:

`mysql -u root -p`

* Once logged in, issue the following command to create the database:

`create database store;`

* Grant permissions to a new database account.  Replace <user> and <password> with your own values.

`grant all privileges on store.* to '<user>'@'localhost' identified by '<password>';`

`exit`

## Configure Etherpad-Lite
* Copy c:\Etherpad-Lite\settings.json.template to c:\Etherpad-Lite\settings.json
* Edit settings.json 
  - add your database settings for mysql.
  - set minify to false.

## Start the Server
* Start Etherpad with: 

`cd c:\Etherpad-Lite\node`

`node.exe server.js`

