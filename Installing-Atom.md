 Installation Instructions for Linux/Unix

 PPA
<table><tr><td bgcolor=#808080>
 sudo add-apt-repository ppa:webupd8team/atom
 <br>
 sudo apt-get update  
 </br>
 <br>
 sudo apt-get install atom
</br>
<br>
</br>
<br>
 sudo apt-get remove atom
</br>
<br>
 sudo add-apt-repository --remove ppa:webupd8team/atom
</br>
<br>
 sudo apt-get autoremove
</br>
</td></tr></table>

 DEB


wget https://github.com/atom/atom/releases/download/v1.7.4/atom-amd64.deb
sudo dpkg -i atom-amd64.deb


Building geth requires both a Go (version 1.7 or later) and a C compiler.
You can install them using your favourite package manager.
Once the dependencies are installed, run

    make geth

or, to build the full suite of utilities:

    make all

## Executables