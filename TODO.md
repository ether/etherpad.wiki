#TODO
##IMPORTANT TODOS

* read/write to database <-- high priority
    * simple with zero config (sqllite or alfred.js, depends on what is better)
    * for bigger installations (mysql or redis)
* plugin framework that allows stuff like:
    * import/export
    * chat
    * timeline
    * saved revisions
* Create a good Documentation with JSDOC. We're still searching for a toolkit thats supports node.js modules
* Create tests

##BUGS

* ?

##NICE TO HAVE

Feel free to add a +1/-1 with your name if you like or dislike the idea

* small balloon indicating name floating above cursor (you could get rid of userlist easier this way) Like on Google Wave
* benchmark etherpad-lite vs. etherpad
* compress the javascript before sending it to the client
* Something like the Pro Feature in Etherpad. A place where you can organize your pads
* Export via Latex, so we can transform it with PanDoc to all lot of formats (q: why latex, and not markdown? or at least, it'd be nice to leave room for a range of structured formats; perhaps also worth noting that pandoc has a json representation of its internal document representation)
* Creating a Pad requires a Password, this passwort can be used to admininstrate the Pad
* Import/Export in native JSON with full pad history & authordata
* heading support for longer documents (and automatic tables of contents, etc.; both this and blockquotes will also enhance export to LaTeX, HTML, etc.)
* blockquotes