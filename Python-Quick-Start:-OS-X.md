Homebrew is the preferred package manager for OS X. [Uninstall MacPorts](http://guide.macports.org/chunked/installing.macports.uninstalling.html) and [uninstall Fink](http://www.finkproject.org/faq/usage-fink.php#removing) if you are using either, as they may conflict or cause issues with Homebrew. Then, [install Homebrew](http://mxcl.github.io/homebrew/#selectable) if you haven't already.

Ensure Homebrew is up-to-date:

    brew update

Ensure Homebrew issues no warnings and is ready to go. If you see a lot of warnings, you can usually proceed without correcting all of them:

    brew doctor

Use Homebrew's Python, because using the Python that ships with OS X sometimes causes issues:

    brew install python

Install virtualenv and virtualenvwrapper, which are used to isolate Python project dependencies. `pip` is Python's package manager, used to install libraries, and was installed when Python was installed.

    sudo pip install virtualenv virtualenvwrapper

Make a directory to store your project-specific dependencies ("virtual environments"):

    mkdir $HOME/.virtualenvs

Find out what UNIX shell you are using:

    echo $SHELL

If you are using `/bin/bash`, run the following to have virtualenvwrapper load when you start your shell:

    echo "export WORKON_HOME=\$HOME/.virtualenvs" >> $HOME/.bashrc
    echo "source /usr/local/bin/virtualenvwrapper.sh" >> $HOME/.bashrc
    source $HOME/.bashrc

If you are using `/bin/zsh`, run:

    echo "export WORKON_HOME=\$HOME/.virtualenvs" >> $HOME/.zshrc
    echo "source /usr/local/bin/virtualenvwrapper.sh" >> $HOME/.zshrc
    source $HOME/.zshrc

You can now create and load a virtual environment. The `--system-site-packages` switch gives the new virtual environment access to any global Python packages:

    mkvirtualenv --system-site-packages name_of_your_project

Within a virtual environment, you can install libraries using `pip`, and they will only be visible within that virtual environment:

    pip install lxml

If you close your terminal or window and want to resume working within a virtual environment, run:

    workon name_of_your_project