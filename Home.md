# DoSomething.org Real Time Activity Feed

This project displays activity across the DoSomething.org web and mobile services. This wiki contains the technical documentation needed to develop & maintain the feed.


## Installation - BlackAngus Server (DoSomething.org Office)

### Connect

SSH into the Black Angus server under your account. Once you're logged in,

```
sudo -s
cd /var/www/lobby/
```

### Git

(This is to make sure the code remains in the `/lobby/` folder and not `/lobby/ds-realtime-feed/`.)

```
git init
git remote add origin git@github.com:DoSomething/mbc-activityStats.git
git fetch
git reset --hard origin/master
```

### Install

* Node dependencies
* [Forever](https://github.com/nodejitsu/forever)
* vpnc

```
npm install
npm install forever -g
yum install vpnc
```

### Configuration

Download the application configurations from the DoSomething.org tech wiki:

```
wget https://sites.google.com/a/dosomething.org/tech/server/realtimefeed/datafeed-configs.zip?attredirects=0&d=1
unzip config.zip
rm -rf config.zip
```

Create base member count file
```
cd /var/www/lobby
touch count.json
nano count.json
{"total":2593579}
```

Configure VPNC, get the details from the tech wiki (Servers > Rackspace > Accessing your environment):

```
cp /etc/vpnc/default.conf /etc/vpnc/dashboard.conf
nano (or editor of choice) dashboard.conf
```

Edit the file to look like this, values are in the same order listed in the [wiki](https://sites.google.com/a/dosomething.org/tech/server/rackspaceprivatecloud-openstack/original-welcome-message?pli=1):

```
IPSec gateway 98.xxx.xxx.xxx (replace with actual IP)
IPSec ID <redacted>
IPSec secret <redacted>
Xauth username <redacted>
Xauth password <redacted>
```

### Run

```
cd /var/www/lobby
vpnc dashboard.conf
forever start index.js
```

### Deploying, Logs and Maintenance

Deploying:

```
cd /var/www/lobby
git pull origin master
forever restart index.js
forever restart monitor.js (if applicable)
```

Logs:

```
forever logs index.js
forever logs monitor.js
```

Restarting:
```
vpnc-disconnect
vpnc dashboard.conf
forever restart index.js
forever restart monitor.js (if applicable)
```

Command reference:

```
forever --help
```

Hubot Command reference:

@george dsfeed <command>
The commands are, deploy -> pulls the latest code from master branch and restarts server restart-servers -> restarts the web server & monitor script restart-vpn -> in the event the monitor script fails, this will force restart the vpn. Note, you will probably have to also restart the servers in order for them to reconnect.

## Installation - Local Machine

First, follow the instructions located on the tech wiki [here](https://sites.google.com/a/dosomething.org/tech/server/rackspaceprivatecloud-openstack/original-welcome-message?pli=1) to set up VPN access for your computer. This will allow the Dashboard to connect to RabbitMQ and parse the user information that is provided by it.
Next, run the following in your terminal:

```
git clone https://github.com/DoSomething/DS-Realtime-Feed.git
cd DS-Realtime-Feed
npm install
```

Next, make sure you download the dashboard config files from https://sites.google.com/a/dosomething.org/tech/server/realtimefeed and place them in the DS-realtime-feed directory. Also create a count.json file and put the following in it:
```
{"total":2593579}
```

Finally, run:

```
node index.js
open http://localhost:3000
```