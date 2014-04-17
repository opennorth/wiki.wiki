## Xcode

If you haven't already installed Xcode, you can download it from the App Store. From within Xcode, install the Command Line Tools.

## Homebrew

Homebrew is the preferred package manager for OS X. [Uninstall MacPorts](http://guide.macports.org/chunked/installing.macports.uninstalling.html) and [uninstall Fink](http://www.finkproject.org/faq/usage-fink.php#removing) if you are using either, as they may conflict or cause issues with Homebrew. Then, [install Homebrew](http://brew.sh/) if you haven't already.

Ensure Homebrew is up-to-date:

    brew update

Ensure Homebrew issues no warnings and is ready to go. If you see a lot of warnings, you can usually proceed without correcting all of them:

    brew doctor

## Git

Install Git:

    brew install git

## MongoDB

Install MongoDB and follow the post-installation instructions:

    brew install mongodb

You can refer to the instructions at any time with:

    brew info mongodb

## Python and virtualenv

Use Homebrew's Python, because using the Python that ships with OS X sometimes causes issues:

    brew install python

`pip` is Python's package manager, used to install libraries, and was installed when Python was installed. If it was not installed, run:

    easy_install pip

Install virtualenv and virtualenvwrapper, which are used to isolate Python project dependencies.

    pip install virtualenv virtualenvwrapper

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

You can now create and load a virtual environment:

    mkvirtualenv name_of_your_project

Within a virtual environment, you can install libraries using `pip`, and they will only be visible within that virtual environment:

    pip install lxml

If you close your terminal or window and want to resume working within a virtual environment, run:

    workon name_of_your_project

## GDAL and PostGIS

    brew install gdal-grass

When installing `gdal-grass`, you may see a warning to install [XQuartz](http://xquartz.macosforge.org/).

GeoDjango is not compatible with PostGIS 2.0, so you must use PostGIS 1.5. PostGIS 1.5 is not compatible with PostgreSQL 9.2, so you must use PostgreSQL 9.0. Access older versions with:

    brew tap homebrew/versions

Install PostgreSQL 9.0:

    brew install postgresql9

Follow the PostgreSQL post-installation instructions:

    brew info postgresql9

If you already have PostGIS 2.0, run:

    brew unlink postgis

Install PostGIS 1.5:

    brew install postgis15

Create a PostGIS template database:

    createdb -h localhost -E UTF-8 template_postgis

To spatially-enable the database, you must load PostGIS definitions files. You can use `locate` (Linux) or `mdfind` (OS X) to find these files.

    psql -h localhost -d template_postgis -f /usr/local/Cellar/postgis15/1.5.8/share/postgis/postgis.sql
    psql -h localhost -d template_postgis -f /usr/local/Cellar/postgis15/1.5.8/share/postgis/spatial_ref_sys.sql

If either of the `psql` commands fail with `could not access file "$libdir/postgis-1.5": No such file or directory`:

    brew rm postgis15
    brew install postgis15

Paste all the following commands as a single block:

    cat <<EOS | psql -h localhost -d template_postgis
    UPDATE pg_database SET datistemplate = TRUE WHERE datname = 'template_postgis';
    GRANT ALL ON geometry_columns TO PUBLIC;
    GRANT ALL ON geography_columns TO PUBLIC;
    GRANT ALL ON spatial_ref_sys TO PUBLIC;
    VACUUM FREEZE;
    EOS

You can now create databases with:

    createdb -h localhost database_name -T template_postgis

## Troubleshooting

If you encounter the error `Error: pg_config executable not found.`, the quick solution is to create a symlink to `pg_config`.

Once you have Django installed, you should be able to run:

    python -c "from django.contrib.gis.gdal import libgdal"

If you encounter an error containing:

    Library not loaded: /usr/local/lib/libsqlite3.0.8.6.dylib

Or:

    Library not loaded: /usr/local/lib/libproj.0.6.6.dylib

Check the `Referenced from:` line and `brew rm` and `brew install` the mentioned package, e.g. `gdal-grass` for `libgdal.dylib`, `libspatialite` for `libspatialite.dylib`, `libgeotiff` for `libgeotiff.2.dylib`, etc.
