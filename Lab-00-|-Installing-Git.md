To use Git ,We first need it to be present in our system. There are numerous ways to install Git depending on the OS distribution. 
# Installing Git on Linux 
## Via package manager 
### Debian/Ubuntu

Steps to install Git 

1 $ sudo apt-get update

2 $ sudo apt-get install git

3 $ git --version

4 $ git config --global user.name

5 $ git config --global user.email

### fedora

Steps to install Git 

1 $ sudo dnf/yum install git


2 $ git --version

3 $ git config --global user.name

4 $ git config --global user.email

## Via Source
### Debian/Ubuntu

Steps to install Git 

1 $ sudo apt-get update

2 $ sudo apt-get install libcurl4-gnutls-dev libexpat1-dev gettext libz-dev libssl-dev asciidoc xmlto docbook2x

3 $ git clone https://git.kernel.org/pub/scm/git/git.git

4 $ make all doc info prefix=/usr

5 $ sudo make install install-doc install-html install-info install-man prefix=/usr


### Fedora

Steps to install Git 

1 $ sudo dnf install curl-devel expat-devel gettext-devel openssl-devel perl-devel zlib-devel asciidoc xmlto docbook2X

2 $ sudo ln -s /usr/bin/db2x_docbook2texi /usr/bin/docbook2x-texi

3 $ git clone https://git.kernel.org/pub/scm/git/git.git

4 $ make all doc prefix=/usr

5 $ sudo make install install-doc install-html install-man prefix=/usr

# Installing Git on Windows

Download the latest Git for Windows installer.

When you've successfully started the installer, you should see the Git Setup wizard screen. Follow the Next and Finish prompts to complete the installation. The default options are pretty sensible for most users.

Open a Command Prompt (or Git Bash if during installation you elected not to use Git from the Windows Command Prompt).

Run the following commands to configure your Git username and email using the following commands, replacing Emma's name with your own. These details will be associated with any commits that you create:

$ git config --global user.name "Emma Paris" $ git config --global user.email 


# Installing Git on Mac
Download the latest Git for Mac installer.

Follow the prompts to install Git.

Open a terminal and verify the installation was successful by typing git --version:

$ git --version
Configure your Git username and email using the following commands, replacing Emma's name with your own. These details will be associated with any commits that you create:

$ git config --global user.name 
 $ git config --global user.email



