Welcome to the hello-world wiki!
# Debian8 and vpython
## system and installed software update
`apt-get update`

`apt-get upgrade`

`aptitude update`

`aptitude upgrade`

`aptitude dist-upgrade`


## vim
`aptitude install vim`
## sudo 


`apt-get install sudo`

`chmod u-w /etc/sudoers`

`vim /etc/sudoers`

`chmod u-w /etc/sudoers`

## change locale and input method
`aptitude install locales`

`dpkg-reconfigure locales`

`aptitude install fcitx fcitx-frontend-all fcitx-module-x11 `

`apt-get install ttf-arphic-uming `

`apt-get install xfonts-intl-chinese `

`apt-get install xfonts-wqy  `

`apt-get install scim`

`apt-get install scim-chinese `

`apt-get install scim-pinyin  `

`apt-get install fcitx-ui-classic `

`apt-get install fcitx fcitx-table-wubi-large fcitx-ui-classic fcitx-ui-light fcitx-frontend-gtk3 fcitx-config-gtk`

## git
`aptitude install git`
## pip and vpython
`sudo apt-get install python-setuptools python-dev build-essential`

`sudo aptitude insall libboost-python-dev`

`apt-get install python-mysqldb`
### pip

`easy_install python-pip`

`easy_install python3-pip`
### ~/.pip/pip.conf

`[global]`

`timeout = 6000`

`index-url = http://e.pypi.python.org/simple`

`[install]`

`use-mirrors = true`

`mirrors = http://e.pypi.python.org`


### other content using pip

`pip install python-memcached`

`/usr/local/bin/pip install vpython`

`/usr/local/bin/pip install vpython --upgrade`

`sudo apt-get install python-visual `
## other python package

### matplotlib
`sudo aptitude install libfreetype6-dev libpng-dev`

`aptitude install build-dep python-matplotlib`

`sudo aptitude install pkg-config`

`sudo pip install matplotlib --upgrade`

### mayavi
`sudo aptitude install python-vtk`

` aptitude install python-wxgtk3.0 python-wxgtk3.0-dev`

`python -c "import vtk`

`sudo pip install mayavi`

### Mpmath:
`sudo pip install mpmath`
### Pandas
`sudo pip install pandas`
### PIL

### PyVISA
`sudo pip install pyvisa`


### SciPy
`sudo aptitude install python-scipy`
### Sphinx
`sudo aptitude install python-sphinx`

### SWIG
### SyFi
` sudo aptitude install python-syfi`

### SymPy
`sudo aptitude install python-sympy`
### VisIt
`sudo pip install visit`
### SciKits

### ipython notebook
`sudo aptitude install libffi-dev`

`sudo aptitude install libssl-dev`

`sudo pip install paramiko`

`sudo pip install ipython update`

`sudo pip install jupyter`

`sudo pip install ivisual`

# java8
## 1. 添加 Java 8 PPA源

编辑一个新的ppa文件：
`$ sudo vim /etc/apt/sources.list.d/Java-8-debian.list`
往文件中添加以下内容：

`deb http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main`
`deb-src http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main`

然后导入GPG key：
`$ sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys EEA14886`
## 2. 安装Java 8

使用以下命令来更新apt缓存并安装java8

`$ sudo apt-get update`
`$ sudo apt-get install oracle-java8-installer`
## 3. 配置 JAVA环境

使用以下命令可以快速设置环境变量
`$ sudo apt-get install oracle-java8-set-default`

# issue
## gnome-terminal start up error
`dbus-launch gnome-terminal`
## pip fails with 'ImportError: No module named packaging.version'
`sudo -i`

`apt-get purge -y python-pip`

`wget https://bootstrap.pypa.io/get-pip.py`

`python ./get-pip.py`

`apt-get install python-pip`