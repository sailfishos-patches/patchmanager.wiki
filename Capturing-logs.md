### Just a rough collection in order to get started

To collect the log of all of all interactive components of Patchmanager:

`devel-su journalctl -al _COMM=jolla-settings + _EXE=/usr/sbin/patchmanager + _EXE=/usr/bin/patchmanager-dialog > patchmanager.log`

Source: https://openrepos.net/content/coderus/patchmanager-30

<br />

To check if Patchmanager's service demon has properly started:

`systemctl status -al dbus-org.SfietKonstantin.patchmanager.service`

Source: https://web.archive.org/web/20200922053002/https://openrepos.net/comment/25666#comment-25666

<br />

Superseded by first example on this page: https://web.archive.org/web/20200922041227/https://openrepos.net/comment/25667