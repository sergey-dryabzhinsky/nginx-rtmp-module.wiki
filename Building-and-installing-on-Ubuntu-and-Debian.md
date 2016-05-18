Install build dependencies:

`sudo apt-get update`

`sudo apt-get --no-install-recommends --yes install git`

`sudo apt-get --no-install-recommends --yes build-dep nginx`

Get nginx sources from repository:

`cd /tmp`

`apt-get source nginx`

`cd nginx-[version-number]`

Clone nginx-rtmp-module to modules directory:

`git clone https://github.com/sergey-dryabzhinsky/nginx-rtmp-module.git debian/modules/nginx-rtmp-module`

`vi debian/rules`

Add this to `common_configure_flags` or `full_configure_flags` and `extras_configure_flags`:

`--add-module=$(MODULESDIR)/nginx-rtmp-module \`

Build nginx packages on 4 cores:

`dpkg-buildpackage -b -j4`

Install nginx-full:

`sudo dpkg -i ../nginx-common*.deb ../nginx-full*.deb ../libnginx-mod*.deb`

`sudo service nginx status`

`sudo service nginx start` if nginx isn't running.

[Source](http://serverfault.com/questions/227480/installing-optional-nginx-modules-with-apt-get)