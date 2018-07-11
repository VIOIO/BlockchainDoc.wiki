 Installation Instructions for Linux/Unix



##  PPA
Once the dependencies are installed, run

     sudo add-apt-repository ppa:webupd8team/atom
     sudo apt-get update
     sudo apt-get install atom

     sudo apt-get remove atom
     sudo add-apt-repository --remove ppa:webupd8team/atom
     sudo apt-get autoremove

or, to build the full suite of utilities:

 wget https://github.com/atom/atom/releases/download/v1.7.4/atom-amd64.deb
 sudo dpkg -i atom-amd64.deb

## Executables