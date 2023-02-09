## Install ruby
 - Install `rbenv`: https://github.com/rbenv/rbenv#basic-git-checkout
 - Install ruby 3.1.2: `rbenv install 3.1.2`
 - Set global ruby version: `rbenv global 3.1.2`

## Start `metadata-server-mock`

- Checkout
```
mkdir apps
cd apps
git clone https://github.com/piotr-iohk/metadata-server-mock.git
```
- Configure ruby version and dependencies
```
cd metadata-server-mock
bundle install
```
- Start benchmark app in a `screen` session

```
$ screen -dmS metadata-server-mock ./start
$ screen -ls
There is a screen on:
	51642.metadata-server-mock	(02/09/23 20:32:01)	(Detached)
```

> :warning: **Note!** The application by default will start on port `4441`. Therefore it is required to open this port on the server such that one can access it as `http://<host>:4441`. Alternatively it can be probably configured with some webserver as `nginx`.

Et voilà! 
http://ec2-18-156-193-207.eu-central-1.compute.amazonaws.com:4441/	