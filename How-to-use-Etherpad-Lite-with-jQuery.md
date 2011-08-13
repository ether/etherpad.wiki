# How to use Etherpad Lite with jQuery

## Description
The [Etherpad Lite jQuery plugin](https://github.com/johnyma22/etherpad-lite-jquery-plugin) easily allows you to add a pad from Etherpad in a web page. It injects the pad contents into a div using iframes.

## Usage
Include jQuery.js, include etherpad.js, assign a pad to a div. If you get confused look at the examples in index.html

Example #1: Sets the pad id and puts the pad in the div
    <pre>$('#examplePadBasic').pad({'padId':'test'});</pre>

Example #2: Sets the pad id, some more parameters and puts the pad in the div
    <pre>$('#examplePadBasic').pad({'padId':'test','showChat':'true'});</pre>

Available options and parameters <pre>
'host'             : 'http://beta.etherpad.org', // the host and port of the Etherpad instance, by default the foundation will host your pads for you
'baseUrl'          : '/p/', // The base URL of the pads
'showControls'     : false, // If you want to show controls IE bold, italic etc.
'showChat'         : false, // If you want to show the chat button or not
'showLineNumbers'  : false, // If you want to show the line numbers or not
'userName'         : 'unnamed' // The username you want to pass to the pad.</pre>