To deploy the site through a Git post-receive hook ([as documented by Jekyll](http://jekyllrb.com/docs/deployment-methods/#automated-methods)), first install the prerequisites for RVM on the server:

    sudo apt-get install build-essential openssl libreadline6 libreadline6-dev curl git-core zlib1g zlib1g-dev libssl-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt-dev autoconf libc6-dev ncurses-dev automake libtool bison subversion pkg-config

Then, become the `deployer` user and run:

```bash
curl -L https://get.rvm.io | bash -s stable --ruby
echo '[[ -s "$HOME/.rvm/scripts/rvm" ]] && . "$HOME/.rvm/scripts/rvm"' >> ~/.bashrc
mkdir opennorth.ca.git opennorth.ca
cd opennorth.ca.git
git --bare init
cp hooks/post-receive.sample hooks/post-receive
```

Change the first line of `hooks/post-receive` to `#!/bin/bash` and add the lines:

```bash
PATH=$PATH:$HOME/.rvm/bin
TMP_GIT_CLONE=$HOME/tmp/opennorth.ca
git clone $HOME/opennorth.ca.git $TMP_GIT_CLONE
cd $TMP_GIT_CLONE
source $HOME/.rvm/scripts/rvm
bundle
bundle exec rake deploy[opennorth.ca,/srv/www/opennorth.ca/public]
bundle exec rake deploy[nordouvert.ca,/srv/www/nordouvert.ca/public]
bundle exec rake deploy[blog.opennorth.ca,/srv/www/blog.opennorth.ca/public]
bundle exec rake deploy[blogue.nordouvert.ca,/srv/www/blogue.nordouvert.ca/public]
rm -Rf $TMP_GIT_CLONE
```

Locally, add a remote repository:

    git remote add deploy deployer@opennorth.ca:~/opennorth.ca.git

Now you can:

    git push deploy master