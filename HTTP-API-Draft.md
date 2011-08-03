# HTTP API Draft

## What is this API?!
The idea is to give another application control over user and pad management. This would allow Etherpad-Lite to be embedded as a plug-in to existing systems. The system can keep there user management and authentication and can map it via api to etherpad lite.

## Request Format

The API will be accessible via HTTP. HTTP Requests will be in the format /api/$APIVERSION/%FUNCTIONNAME%. Parameters will be a transmitted via HTTP POST. $APIVERSION is 1

## Response Format
Responses are valid JSON in the following format:

```js
{
  "code": number,
  "message": string,
  "data": obj
}
```

* **code** a return code
  * **0** everything ok
  * **1** wrong parameters
  * **2** internal error
  * **3** no such function
* **message** a status message. Its ok if everything is fine, else it contains an error message
* **data** the payload

## Data Types

* **groupID** a number, the id of a group
* **sessionID** a string, the unique id of a session. Format is s.16RANDOMCHARS, for example s.s8oes9dhwrvt0zif
* **authorID** a string, the unique id of an author. Format is g.16RANDOMCHARS, for example g.s8oes9dhwrvt0zif
* **padID** a string, format is GROUPID$PADNAME, for example the pad test of group 4 has padID 4$test

## Authentication

Authentication works via a token that is sent with each request as a post parameter.  There is a single token per Etherpad-Lite deployment.  This token will be defined in the Etherpad-Lite config and the requesting application. Token management will not be exposed through this API. 

## Node Interoperability

All functions will also be available through a node module accessable from other node.js applications.

## Groups
Pads can belong to a group. There will always be public pads that doesn't belong to a group (or we give this group the id 0)

* **createGroup()** creates a new group <br><br>*Example returns:*
  * `{code: 0, message:"ok", data: {groupID: 5}}`

* **getMappedGroup4(groupMapper)** this functions helps you to map your application group ids to etherpad lite group ids <br><br>*Example returns:*
  * `{code: 0, message:"ok", data: {groupID: 7}}`

* **deleteGroup(groupID)** deletes a group <br><br>*Example returns:*
  * `{code: 0, message:"ok", data: null}`
  * `{code: 1, message:"There is no group for this groupID", data: null}`

* **listPads(groupID)** returns all pads of this group<br><br>*Example returns:*
  * `{code: 0, message:"ok", data: {padIDs : ["3$test", "3$test2"]}`
  * `{code: 1, message:"There is no group for this groupID", data: null}`

* **createPad(groupID, padName [, text])** creates a new pad in this group <br><br>*Example returns:*
  * `{code: 0, message:"ok", data: null}`
  * `{code: 1, message:"pad does already exist", data: null}`
  * `{code: 1, message:"There is no group for this groupID", data: null}`

## Author
Theses authors are bind to the attributes the users choose (color and name). 

* **createAuthor([name])** creates a new author <br><br>*Example returns:*
  * `{code: 0, message:"ok", data: {authorID: 5}}`

* **getMappedAuthor4(authorMapper [, name])** this functions helps you to map your application author ids to etherpad lite author ids <br><br>*Example returns:*
  * `{code: 0, message:"ok", data: {authorID: 5}}`

-> can't be deleted cause this would involve scanning all the pads where this author was

## Session
Sessions can be created between a group and a author. This allows an author to access more than one group. The sessionID will be set as a cookie to the client and is valid until a certian date.

* **createSession(groupID, authorID, validUntil)** creates a new session <br><br>*Example returns:*
  * `{code: 0, message:"ok", data: {sessionID: 5}}`
  * `{code: 1, message:"groupID doesn't exist", data: null}`
  * `{code: 1, message:"authorID doesn't exist", data: null}`
  * `{code: 1, message:"validUntil is in the past", data: null}`

* **deleteSession(sessionID)** deletes a session <br><br>*Example returns:*
  * `{code: 1, message:"ok", data: null}`
  * `{code: 1, message:"sessionID does not exist", data: null}`

* **getSessionInfo(sessionID)** returns informations about a session <br><br>*Example returns:*
  * `{code: 0, message:"ok", data: {authorID: 5, groupID: 7, validUntil: 1312201246}}`
  * `{code: 1, message:"sessionID does not exist", data: null}`

* **listSessionsOfGroup(groupID)** returns all sessions of a group <br><br>*Example returns:*
  * `{code: 0, message:"ok", data: {32: {authorID: 5, groupID: 7, validUntil: 1312201246}, 53: {authorID: 3, groupID: 2, validUntil: 1312201216}}}`
  * `{code: 1, message:"groupID does not exist", data: null}`

* **listSessionsOfAuthor(authorID)** returns all sessions of an author <br><br>*Example returns:*
  * `{code: 0, message:"ok", data: {32: {authorID: 5, groupID: 7, validUntil: 1312201246}, 53: {authorID: 3, groupID: 2, validUntil: 1312201216}}}`
  * `{code: 1, message:"authorID does not exist", data: null}`

* **deleteAllSessionsOfGroup(groupID)** deletes all sessions of a group <br><br>*Example returns:*
  * `{code: 0, message:"ok", data: null}`
  * `{code: 1, message:"groupID does not exist", data: null}`

* **deleteAllSessionsOfAuthor(authorID)** deletes all sessions of an author <br><br>*Example returns:*
  * `{code: 0, message:"ok", data: null}`
  * `{code: 1, message:"authorID does not exist", data: null}`

## Pad Content

Pad content can be updated and retrieved through the API

* **getText(padID, [rev])** returns the text of a pad <br><br>*Example returns:*
  * `{code: 0, message:"ok", data: {text:"Welcome Text"}}`
  * `{code: 1, message:"padID does not exist", data: null}`

* **setText(padID, text)** sets the text of a pad <br><br>*Example returns:*
  * `{code: 0, message:"ok", data: null}`
  * `{code: 1, message:"padID does not exist", data: null}`
  * `{code: 1, message:"text too long", data: null}`

## Pad
Group pads are normal pads, but with the name schema GROUPID$PADNAME. A security manager controls access of them and its forbidden for normal pads to include a $ in the name. 

* **getRevisionsCount(padID)** returns the number of revisions of this pad <br><br>*Example returns:*
  * `{code: 0, message:"ok", data: {revisions: 56}}`
  * `{code: 1, message:"padID does not exist", data: null}`

* **deletePad(padID)** deletes a pad <br><br>*Example returns:*
  * `{code: 0, message:"ok", data: null}`
  * `{code: 1, message:"padID does not exist", data: null}`

* **getReadOnlyLink(padID)** returns the read only link of a pad <br><br>*Example returns:*
  * `{code: 0, message:"ok", data: null}`
  * `{code: 1, message:"padID does not exist", data: null}`

* **setPublic(padID, publicStatus)** sets a boolean for the public status of a pad <br><br>*Example returns:*
  * `{code: 0, message:"ok", data: null}`
  * `{code: 1, message:"padID does not exist", data: null}`

* **isPublic(padID)** return true of false <br><br>*Example returns:*
  * `{code: 0, message:"ok", data: {publicStatus: true}}`
  * `{code: 1, message:"padID does not exist", data: null}`

* **setPassword(padID, password)** returns ok or a error message <br><br>*Example returns:*
  * `{code: 0, message:"ok", data: null}`
  * `{code: 1, message:"padID does not exist", data: null}`

* **isPasswordProtected(padID)** returns true of false <br><br>*Example returns:*
  * `{code: 0, message:"ok", data: {passwordProtection: true}}`
  * `{code: 1, message:"padID does not exist", data: null}`

## Examples

[brackets] are the parameters passed via HTTP POST.

### Example 1

A portal (such as WordPress) wants to give a user access to a new pad. Let's assume the user have the internal id 7 and his name is michael. 

Portal maps the internal userid to an etherpad author. 

> Request: http://pad.domain/api/getMappedAuthor4 [key=secret,authorMapper=7] 
> 
> Response: `{code: 0, message:"ok", data: {authorID: g.s8oes9dhwrvt0zif}}`

Portal maps the internal userid to an etherpad group:

> Request: http://pad.domain/api/getMappedGroup4 [key=secret,groupMapper=7] 
> 
> Response: `{code: 0, message:"ok", data: {groupID: 72}}`

Portal creates a pad in the userGroup

> Request: http://pad.domain/api/createPad [key=secret,groupID=72, padName"samplePad", text="This is the first sentence in the pad."] 
> 
> Response: `{code: 0, message:"ok", data: null}`

Portal starts the session for the user on the group:

> Request: http://pad.domain/api/createSession [key=secret,groupID=72, authorID=ExampleUser, validUntil=1312201246]
> 
> Response: `{"data":{"sessionID": "s.s8oes9dhwrvt0zif"}}`

Portal places the cookie "sessionID" with the given value on the client and creates an iframe including the pad.

### Example 2

A portal (such as WordPress) wants to transform the contents of a pad that multiple admins edited into a blog post.

Portal retrieves the contents of the pad for entry into the db as a blog post:

> Request: http://pad.domain/api/getText [key=secret,padID=7$123] 
> 
> Response: `{code: 0, message:"ok", data: {text:"Welcome Text"}}`

Portal submits content into new blog post

> Portal.AddNewBlog(content)
>
