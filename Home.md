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
`aptitude install ipython python2.7-dev`

`apt-get install python-mysqldb`

`esay_install python-pip`

`easy_install python3-pip`

`pip install python-memcached`

`/usr/local/bin/pip install vpython`

`/usr/local/bin/pip install vpython --upgrade`

`sudo apt-get install python-visual `

# issue
## gnome-terminal start up error
`dbus-launch gnome-terminal`