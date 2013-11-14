To simplify system setup for Debian and Ubuntu users, cmonkey-python is also made available as a Debian package.

You can install this together with its dependencies using

```
sudo dpkg -i cmonkey-python*.deb
```
Depending on your configuration, this might result in dpkg reporting dependency issues. In this case, execute
```
sudo apt-get -f install
```
to instruct your Debian/Ubuntu system to install the required dependencies.

Note that in order to use MEME, you will need to have MEME installed and available in your $PATH.



