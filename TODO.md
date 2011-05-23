#TODO
##IMPORTANT TODOS

* read/write to database 
    * done, but still a bit buggy and not battle tested.
* plugin framework that allows stuff like:
    * import/export
    * chat
    * timeline
    * saved revisions
    * -> We need a hook system, that may be the first hook system that works async. We should find out if somebody already realized something similar. 
* Create a good Documentation with JSDOC. Look this thread on the node.js mailinglist [[http://groups.google.com/group/nodejs/browse_thread/thread/c55e3d55dab6ba9d/70c3b508207903e1?lnk=gst&q=documentation#70c3b508207903e1]]
    * Very important, because I think some code has to be rewritten, this could help. (Hans)
* Create tests and may some kind of code style checker
* Minify CSS & Javascript before sending it to the client.

##NICE TO HAVE

Feel free to add a +1/-1 with your name if you like or dislike the idea

* small balloon indicating name floating above cursor (you could get rid of userlist easier this way) Like on Google Wave
* benchmark etherpad-lite vs. etherpad
* Something like the Pro Feature in Etherpad. A place where you can organize your pads
    * Should be a plugin? (Hans)
* Export via Latex, so we can transform it with PanDoc to all lot of formats (q: why latex, and not markdown? or at least, it'd be nice to leave room for a range of structured formats; perhaps also worth noting that pandoc has a json representation of its internal document representation)
* Creating a Pad requires a Password, this password can be used to administrate the Pad
* Import/Export in native JSON with full pad history & authordata
* heading support for longer documents (and automatic tables of contents, etc.; both this and blockquotes will also enhance export to LaTeX, HTML, etc.)
* blockquotes