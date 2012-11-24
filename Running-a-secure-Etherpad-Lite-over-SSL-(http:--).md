(under construction)

By default, Etherpad Lite runs via http:// . This is unsecure. But there is hope: as a server admin you can set up your Etherpad Lite to use the native https server which is part of Node and the Express framework.

The following steps are required.

Basically:

* uncomment the SSL section in the settings.json.template
* generate a file epl-server.key
* self-sign the epl-server.key or let it signed by a Certificate Authority (CA), these steps will be explained below (resulting in a file epl-server.crt)
* deploy the two files (epl-server.key and epl-sever.crt) on your server, so that only the etherpad user can access them
* restart your server
