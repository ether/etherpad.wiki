== IMPORTANT TODOS ==
-- please don't touch this part, Pita 

== Suggestions ==

Feel free to add a +1/-1 with your name if you like or dislike the idea

=== server access ===
* nice urls: refactoring server.js, so that basic calls to a pad use a nice url like ( Solved in https://github.com/Wikinaut/etherpad-lite/commit/2f0e45efe331d7a98c98ae2f3e5d385c6f71878c#commitcomment-707339 )
*: https://www.example.com/pad/padname
and _all_ applets, js, imagess, i.e. all resources (res) use the subdirectory /res
*: https://www.example.com/pad/res/.....
It is currently very difficult to have "nice urls" - see my RewriteRules in the EPL Wiki - and still have difficulties when accessing through firewalls.

The server.js should be cooperative when parsing the requests, I mean, a better server.js can make the most of the RewriteRules obsolete, which will make everything more robust, secure, and testable.

=== installation issues ===
* Make it easier to install and edit and create a one-line install (make) script like npm has (-1 micah -1 emirotin)
* Add instructions for other, non-Debian Linux OS's on the Wiki. (-1 micah +1 emirotin -- put link to external article describing node.js install - would be enough)

=== pad administration ===
* on random pad name creation: before actually creating a random pad name, prompt the user to allow her to modify the generated hash to enable pad names like http://www.example.com/Wikinaut--To-Do-List-xBDztF8hjreDRktteg (assigned to Wikinaut)
* check and sanitize user entered or modified pad names (assigned to Wikinaut)
* Delete pads (+1 toco,+1 devoutskeptic, +1 Masses-Fallacy, +1 scanferla, +1 flosse, +1 erucolindo, +1 JanCBorchardt +1 micah, +1 johnmclear)
* Allow deletion of a pad for the user who created it (implementation idea: when a pad is created, show a long special token hash in an alert box, and store it in the database, perhaps store it in a cookie for this user. When the cookie is present, show a "delete this pad" button for this user.)
* Adminpanel (dashboard) to manage all pads on the server (+1 0ip, +1 toco, +1 devoutskeptic, +1 Maja88, +1 Masses-Fallacy, +1 scanferla, +1 bingjie, +1 bong0, +1 erucolindo, +1 JanCBorchardt). See developer version on http://beta.etherpad.org/example_big.php? and source https://github.com/TomNomNom/etherpad-lite-client .  
* auto-prune the database: remove edit revisions which fulfill some criteria. Examples are: delete the oldest, keep last n revisions, remove m-out-of-n revisions, keep revisions of the last n days... keep the last 200 revisions, but at least one revision per day... keep major revisions, i.e. revisions which differ substantially in more than n characters.

=== import / export ===
* Printbutton (+1 MyPixelsOnYourScreen)
* Import/Export in native JSON with full pad history & authordata (+1 rspeer)
* Plugin system for etherpad lite (+1 themasch, +1 sciflow, +1 woodypl)
* http://code.google.com/p/google-code-prettify/ (easy to integrate and to customize, lightweight)
* Create tests and may some kind of code style checker (+1 rspeer +1 emirotin)
* implement Multimedia (Video/Audio player, Pictures) (+1 0ip, +1 Maja88, +1 devoutskeptic, +1 bingjie, +1 MyPixelsOnYourScreen, -1 rspeer, +1 cronopio, +1 JanCBorchardt, -1 micah, +1 johnmclear)
* Tables (+1 0ip, +1 scanferla , +1 bingjie, +1 jcharaoui, +1 MyPixelsOnYourScreen, -1 rspeer, +1 JanCBorchardt, +1 johnmclear)
* when importing from clipboard or import, have a clean-up function which eliminates excess white spaces, and/or new lines.
* Cleanup exports code (i. e. factor out common code in ExportDokuWiki.js and ExportHtml.js, see #141)

=== page editing and rendering ===
* as a switchable option: mark <s>deletions</s> with "strike-through" attribute instead of actually deleting
* indentation and lists: bullets (already implemented available; unordered list, ul). Add: numbered list (ordered list, ol) (WIP, jtlebi). Add: only indentation without numbers or bullets (done, jtlebi, https://github.com/Pita/etherpad-lite/pull/231)
* More font(-size) options (+1 MyPixelsOnYourScreen, +1 wikinaut: add webfonts and dejavu font http://sourceforge.net/projects/dejavu/develop )
* Display authors in timeslider (+1 devoutskeptic, +1 MyPixelsOnYourScreen, +1 rspeer, +1 erucolindo, +1 wikinaut +1 emirotin, +1 johnmclear +1 kunoFM)
* Ability to hide authorship colors like in EP (+1 Masse-Fallacy +1 MyPixelsOnYourScreen +1 emirotin, +1 johnmclear)
* Interpage links, so etherpad becomes a wiki (+1 MyPixelsOnYourScreen, +1 rspeer, +1 erucolindo, +1 JanCBorchardt)
* RSS Feed for updates (e.g. the 10 most recent pages)
* Syntax highligther plugin: processing, c, ruby, js, ... (+1 0ip, +1 scanferla, +1 devjones, +1 geier, +1 martindale,+1 bong0, +1 rspeer, +1 JanCBorchardt +1 emirotin - I can suggest http://pygmentizer.appspot.com/ ). 60$ bounty for the implementor]( http://gun.io/contracts/7/add-syntax-highlighting-to-etherpad-lite ) & someone tried it before ( https://github.com/Pita/etherpad-lite/issues/121 )
* Anchors for in-doc linking (+1 devoutskeptic, +1 jcharaoui, +1 rspeer, +1 micah)
* Markdown support like pagedown (+1 rspeer), but making something that's both Markdown and live-editable is going to be interesting from an interface point of view. Not impossible, but interesting.
* add a basic spell checker
* add a shortcut function, e.g. a set of pre-programmed abbreviations which gets expanded as you type
* add support for headings, this would be very useful for average to long documents. And, what would be really nice, a dynamically generated clickable table of contents...

=== authentication, authorisation, security, user adminstration, multi-user issues ===
* detect "REMOTE_USER" detected in the server.js - when it is available after a user authentication (Basic or negotiated, i.e. Kerberos)
* External authentication for users (i.e. connect to ldap, oauth, OpenID etc) (+1 sdague, +1 wikinaut)
* Password protected / encrypted pads (+1 0ip, +1 jcharaoui, +1 flosse, +1 MyPixelsOnYourScreen, +1 erucolindo, +1 micah, +1 wikinaut)
* Add teampads/private pads/pro pads, like in the original Etherpad (+1 scanferla, +1 flosse, +1 martindale, +1 JanCBorchardt, +1 cube, +1 micah).

=== miscellaneous ===
* Robustness: the server shouldn't go down over a single error (+1 rspeer)

=== databases ===
* PostgreSQL support (+1 emirotin)
* PhpBB3 Connection/User Sync (+1 jcharaoui, +1 Maja88, +1 martindale)
* MyBB Connection/User Sync
* Joomla Connection/User Sync (+1 justfortherec)

= Comments =
Apparently I'm the first one to use -1's, so I hope I'm not causing offense.

I think adding things that aren't text (multimedia and tables) to an EtherPad would take away some of the "liteness" of EtherPad Lite, causing bloat in the document model and complicating the interface. That kind of feature should be a plugin. --rspeer

I think the work can start with support for pictures, and a button for enable/disable pictures o maybe a document privilege for some user to add/remove pictures. I will fork and study more the code. Thanks for all the work.--cronopio

I am not a techie so i dont know if i just look over something, but i would luv a embed code which just takes out/exports the content of the pad, not the whole editor with all the surrounding editor button. (I am looking for a way where a single central social editing place will update content on several websites at the same time)(MyPixelsOnYourScreen)
