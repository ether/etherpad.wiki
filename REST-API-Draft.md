# REST API Draft

## What is this API?!
The basic idea is to give an other application the possibility to control the pads. This should allow it to find new use cases for pads. The API will be accessible via HTTP. The paths will be like /api/%FUNCTIONNAME%. Parameters will be a send with HTTP POST. The API answers with JSON. Authentication works via a token that is send with the post parameters. This token will be set in the ep-lite config and should be only known by the application (like mysql authentication data). So far its not planed to open this API to the public, cause this forces us to deal with API keys and maximal requests per day and stuff like this. All functions will also be available via a node module to use it in other node.js applications

## Groups
Pads can belong to a group

* `createGroup()` returns the id of the group
* `deleteGroup(groupID)` returns ok or a error message

## GlobalAuthor
Theses authors are bind to the attirbutest the users choose (color and name). 

* `createGlobalAuthor()` returns the id of the author

-> can't be deleted cause this would involve scanning all the pads where this author was

## Session
Sessions can be created between a group and a author. This allows a author to access more than one group. The sessionID will be set as a cookie to the client and is valid until a certian date.

* `createSession(groupID, authorID, validUntil)` returns the sessionID
* `deleteSession(sessionID)` returns ok or a error message
* `getSessionInfo(sessionID)` returns a json object with validUntil, group and author
* `listSessionsOfGroup(groupID)` returns a json array with values to the sessions
* `listSessionsOfAuthor(authorID)` returns a json array with values to the sessions
* `deleteAllSessionsOfGroup(groupID)` returns ok or a error message
* `deleteAllSessionsOfAuthor(authorID)` returns ok or a error message

## Pad
Group pads are normal pads, but with the name schema GROUPID$PADNAME. A security manager controlls the access of them and its forbidden for normal pads to inculde a $ in the name. 

* `listPads(groupID)` returns a json array with all pads
* `createPad(groupID, name, [text])` returns ok or a error message
* `setText(groupID, name, text)` returns ok or a error message
* `getText(groupID, name, [rev])` returns the text of this pad
* `getRevisionsCount(groupID, name)` returns the number of revisions of this pad
* `deletePad(groupID, name)` returns ok or a error message
* `getReadOnlyLink(groupID, name)` returns the read only link of a pad
* `setPublic(groupID, name, publicStatus)` returns ok or a error message
* `isPublic(groupID, name)` return true of false
* `setPassword(groupID, name)` returns ok or a error message
* `isPasswordProtected(groupID, name)` returns true of false