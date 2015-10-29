Install Xcode, Homebrew, and git as in the [[Python Quick Start: OS X]] guide.

Then, install Ruby:

```
brew install rbenv ruby-build
echo 'if which rbenv > /dev/null; then eval "$(rbenv init -)"; fi' >> ~/.bashrc
rbenv install 2.2.0
rbenv global 2.2.0
```

Install Ruby with `rbenv` as above, not with Homebrew.