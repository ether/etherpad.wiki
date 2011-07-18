# Running Etherpad-Lite on Windows

Here is a how-to for installing Etherpad-Lite on windows.

## Required Files
* Download MySQL
* Download Node.js for Windows
* Download Etherpad-Lite
* Download JQuery
* Download node_modules
* Download minify.js

## Install Software
* Install MySQL
* Create the Store DB
* Create a DB User with privileges to the Store DB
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

