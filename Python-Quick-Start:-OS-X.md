[Uninstall MacPorts](http://guide.macports.org/chunked/installing.macports.uninstalling.html) and [uninstall Fink](http://www.finkproject.org/faq/usage-fink.php#removing) if you are using either. Then, [install Homebrew](http://mxcl.github.io/homebrew/#selectable) if you haven't already.

Ensure Homebrew is up-to-date and ready to brew:

    brew update
    brew doctor

Use Homebrew's Python:

    brew install python

Install virtualenv and virtualenvwrapper:

    sudo pip install virtualenv virtualenvwrapper
    mkdir $HOME/.virtualenvs

Find out what shell you are using:

    echo $SHELL

If you are using bash, run:

    echo "export WORKON_HOME=\$HOME/.virtualenvs" >> $HOME/.bashrc
    echo "source /usr/local/bin/virtualenvwrapper.sh" >> $HOME/.bashrc
    source $HOME/.bashrc

If you are using zsh, run:

    echo "export WORKON_HOME=\$HOME/.virtualenvs" >> $HOME/.zshrc
    echo "source /usr/local/bin/virtualenvwrapper.sh" >> $HOME/.zshrc
    source $HOME/.zshrc
