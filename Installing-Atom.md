 Installation Instructions for Linux/Unix



##  PPA
Installed

     sudo add-apt-repository ppa:webupd8team/atom
     sudo apt-get update
     sudo apt-get install atom

Uninstall

     sudo apt-get remove atom
     sudo add-apt-repository --remove ppa:webupd8team/atom
     sudo apt-get autoremove


## DEB
Installed

     wget https://github.com/atom/atom/releases/download/v1.7.4/atom-amd64.deb
     sudo dpkg -i atom-amd64.deb

Uninstall

     dpkg --list
     sudo apt-get --purge remove atom

Referenced
* [atom](https://atom.io/)

