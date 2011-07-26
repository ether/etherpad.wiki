# HTTP API Draft

## What is this API?!
The idea is to give another application control over user and pad management. This would allow Etherpad-Lite to be embedded as a plug-in to existing systems; there will be more deployments of Etherpad-Lite.  

## Request Format

The API will be accessible via HTTP.  HTTP Requests will be in the format /api/%FUNCTIONNAME%. Parameters will be a transmitted via HTTP POST. 

## Response Format
Responses are valid JSON in the following format:

`{
  "data": obj,
  "error": string
}`

The error parameter only exists if there is a problem.

## Authentication

Authentication works via a token that is sent with each request as a post parameter.  There is a single token per Etherpad-Lite deployment.  This token will be defined in the Etherpad-Lite config and the requesting application.  Token management will not be exposed through this API.  

## Node Interoperability

All functions will also be available through a node module accessable from other node.js applications.

## Groups
Pads must belong to a group.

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

## Pad Content

Pad content can be updated and retrieved through the API

* `setText(padID, name, text)` returns ok or a error message
* `getText(padID, name, [rev])` returns the text of this pad

## Pad
Group pads are normal pads, but with the name schema GROUPID$PADNAME. A security manager controls access of them and its forbidden for normal pads to include a $ in the name. 

* `listPads(groupID)` returns a json array with all pads
* `createPad(groupID, name, [text])` returns ok or a error message
* `getRevisionsCount(groupID, name)` returns the number of revisions of this pad
* `deletePad(groupID, name)` returns ok or a error message
* `getReadOnlyLink(groupID, name)` returns the read only link of a pad
* `setPublic(groupID, name, publicStatus)` returns ok or a error message
* `isPublic(groupID, name)` return true of false
* `setPassword(groupID, name)` returns ok or a error message
* `isPasswordProtected(groupID, name)` returns true of false

## Example #1

[brackets] are the parameters passed via HTTP POST.

A portal (such as WordPress) wants to give a user access to a new pad.

Portal creates an account for the user:

> Request: http://pad.domain/api/createGlobalAuthor [key=secret,name=ExampleUser] 
> 
> Response: `{"data":{"userID": 1}}`

Portal creates a group for the user:

> Request: http://pad.domain/api/createGroup [key=secret,name=ExampleGroup] 
> 
> Response: `{"data":{"groupID": 1}}`

Portal creates the pad with permissions to the user and group:

> Request: http://pad.domain/api/createPad [key=secret,group=ExampleGroup, name="Sample Pad", text="This is the first sentence in the pad."] 
> 
> Response: `{"data":{"padID": 1}}`

Portal Starts the Session for the user on the pad:

> Request: http://pad.domain/api/createSession [key=secret,group=ExampleGroup, user=ExampleUser, validUntil=03/01/2011]
> 
> Response: `{"data":{"sessionID": "somesecretsession"}}`

Portal places a cookie with the sessionID on the client and redirects user to the pad.

## Example #2

[brackets] are the parameters passed via HTTP POST.

A portal (such as WordPress) wants to transform the contents of a pad that multiple admins edited into a blog post.

Portal retrieves the contents of the pad for entry into the db as a blog post:

> Request: http://pad.domain/api/getText [key=secret,padID=123] 
> 
> Response: Contents

Portal submits content into new blog post

> Portal.AddNewBlog(content)
>