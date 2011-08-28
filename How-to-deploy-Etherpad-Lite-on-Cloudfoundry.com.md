In case you're not familiar with Cloud Foundry, it's an opensource platform as a service (PaaS) project sponsored by VMware. https://github.com/cloudfoundry

### Register Cloud Foundry account
* Register an account at http://www.cloudfoundry.com/signup
* Install cloud foundry command line tool using gem `gem install vmc`
* Login using your cf account `vmc login you_email_address`

### Get the code and configure
* Get etherpad code with cf support: `git clone git://github.com/andl/etherpad-lite.git; cd etherpad-lite; git checkout cf-support`
* Install node, npm and other dependency as usual.
* Open `settings.json` and modify `pollingDuration` from 20 to **10**. The default 20 seconds polling duration of Socket.io is too long for cloud foundry.

### Upload application and bind mysql
* Move to etherpad-lite folder. Execute `vmc push my-etherpad --no-start --mem 128M -n`. This command create a application called my-etherpad with 128M memory.
* Create a mysql service `vmc create-service mysql`. VMC returns an alias like `Creating Service [mysql-1075b]: OK`
* Bind mysql to application using the alias `vmc bind-service mysql-1075b my-etherpad`
* Start the application `vmc start my-etherpad`

### Example
http://etherpad.cloudfoundry.com/p/hello