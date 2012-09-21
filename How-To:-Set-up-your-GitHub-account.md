1. Create an SSH key pair. On OS X, open [Terminal](http://en.wikipedia.org/wiki/Terminal_(OS_X)), type `ssh-keygen` and press Enter. Skip all the prompts by pressing Enter.
2. Get your SSH public key. On OS X, open Terminal and type `cat ~/.ssh/id_rsa.pub`, press Enter and copy the output to your clipboard.
3. [Create a free GitHub account](https://github.com/signup/free).
4. [Add an SSH key to your GitHub account](https://github.com/settings/ssh). Paste your public key into the "Key" section.
5. Send your GitHub username to James McKinney so that he can add you to the [Open North organization on GitHub](https://github.com/opennorth).

You can now `git clone` any of Open North's repositories.