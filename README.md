# FireFox_42-Installation
Install Firefox on Linux Ubuntu Systems
firefox-42-about

### Open Terminal and run the following commands to install Firefox on 32 bit Linux Ubuntu Systems:


```
 wget https://ftp.mozilla.org/pub/mozilla.org/firefox/releases/42.0/linux-i686/en-US/firefox-42.0.tar.bz2
 tar -xjvf firefox-42.0.tar.bz2
 sudo rm -rf /opt/firefox*
 sudo mv firefox /opt/firefox
 sudo ln -sf /opt/firefox/firefox /usr/bin/firefox
```
Open Terminal and run the following commands to install Firefox on 64 bit Linux Ubuntu Systems:
```
 wget https://ftp.mozilla.org/pub/mozilla.org/firefox/releases/42.0/linux-x86_64/en-US/firefox-42.0.tar.bz2
 tar -xjvf firefox-42.0.tar.bz2
 sudo rm -rf /opt/firefox*
 sudo mv firefox /opt/firefox
 sudo ln -sf /opt/firefox/firefox /usr/bin/firefox
```
Once installed, you can open / start Firefox from Ubuntu Dash or via Terminal. Open Terminal, type firefox and press enter.
