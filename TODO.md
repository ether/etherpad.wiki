#TODO
##IMPORTANT TODOS

-- please don't touch this part, Pita 

##NICE TO HAVE / WISHLIST

Feel free to add a +1/-1 with your name if you like or dislike the idea

* Create a one line install script, like npm has (-1 micah)
* Make it easier to install and edit. (-1 micah)
* Import/Export in native JSON with full pad history & authordata (+1 rspeer)
* Add instructions for other, non-Debian Linux OS's on the Wiki. (-1 micah)
* Plugin system for etherpad lite (+1 themasch, +1 sciflow, +1 woodypl)
* Syntax highligther plugin: processing, c, ruby, js, ... (+1 0ip, +1 scanferla, +1 devjones, +1 geier, +1 martindale,+1 bong0, +1 rspeer, +1 JanCBorchardt)
    * http://code.google.com/p/google-code-prettify/ (easy to integrate and to customize, lightweight)
    * [60$ bounty for the implementor](http://gun.io/contracts/7/add-syntax-highlighting-to-etherpad-lite) & [someone tried it before](https://github.com/Pita/etherpad-lite/issues/121)
* Create tests and may some kind of code style checker (+1 rspeer)
* Ability to hide authorship colors like in EP (+1 Masse-Fallacy +1 MyPixelsOnYourScreen)
* Delete pads (+1 toco,+1 devoutskeptic, +1 Masses-Fallacy, +1 scanferla, +1 flosse, +1 erucolindo, +1 JanCBorchardt +1 micah)
* Manage all pads on the server => Adminpanel (+1 0ip, +1 toco, +1 devoutskeptic, +1 Maja88, +1 Masses-Fallacy, +1 scanferla, +1 bingjie, +1 bong0, +1 erucolindo, +1 JanCBorchardt)
* implement Multimedia (Video/Audio player, Pictures) (+1 0ip, +1 Maja88, +1 devoutskeptic, +1 bingjie, +1 MyPixelsOnYourScreen, -1 rspeer, +1 cronopio, +1 JanCBorchardt, -1 micah)
* Tables (+1 0ip, +1 scanferla , +1 bingjie, +1 jcharaoui, +1 MyPixelsOnYourScreen, -1 rspeer, +1 JanCBorchardt)
* Add teampads/private pads/pro pads, like in the original Etherpad (+1 scanferla, +1 flosse, +1 martindale, +1 JanCBorchardt, +1 cube, +1 micah).
* Password protected / encrypted pads (+1 0ip, +1 jcharaoui, +1 flosse, +1 MyPixelsOnYourScreen, +1 erucolindo, +1 micah, +1 wikinaut)
* Interpage links, so etherpad becomes a wiki (+1 MyPixelsOnYourScreen, +1 rspeer, +1 erucolindo, +1 JanCBorchardt)
    * RSS Feed for updates (e.g. the 10 most recent pages)
* Display authors in timeslider (+1 devoutskeptic, +1 MyPixelsOnYourScreen, +1 rspeer, +1 erucolindo, +1 wikinaut)
* PhpBB3 Connection/User Sync (+1 jcharaoui, +1 Maja88, +1 martindale)
* MyBB Connection/User Sync
* Joomla Connection/User Sync (+1 justfortherec)
* Anchors for in-doc linking (+1 devoutskeptic, +1 jcharaoui, +1 rspeer, +1 micah)
* Markdown support like pagedown
    * (+1 rspeer), but making something that's both Markdown and live-editable is going to be interesting from an interface point of view. Not impossible, but interesting.
* Printbutton (+1 MyPixelsOnYourScreen)
* More font(-size) options (+1 MyPixelsOnYourScreen, +1 wikinaut: add webfonts and dejavu font http://sourceforge.net/projects/dejavu/develop)
* Robustness: the server shouldn't go down over a single error (+1 rspeer)
* External authentication for users (i.e. connect to ldap, oauth, etc) (+1 sdague, +1 wikinaut)

## Comments
Apparently I'm the first one to use -1's, so I hope I'm not causing offense.

I think adding things that aren't text (multimedia and tables) to an EtherPad would take away some of the "liteness" of EtherPad Lite, causing bloat in the document model and complicating the interface. That kind of feature should be a plugin. --rspeer

I think the work can start with support for pictures, and a button for enable/disable pictures o maybe a document privilege for some user to add/remove pictures. I will fork and study more the code. Thanks for all the work.--cronopio