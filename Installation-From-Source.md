# Prerequisites
Before you can compile from sources you need the standard development tools installed such as glibc, autoconf, automake, gcc, git, libadns1-dev, libpthread-stubs0-dev, libpcre3-dev,  libssl-dev, autogen, automake and make.

If you are on a debian based distro you can install all the needed dependencies by referencing the one e2guardian uses by running the following command:

> apt-get build-dep e2guardian

**For that to work** you will need to have a source mirror in your _/etc/apt/sources.list_.

## Getting E2G sources
E2G sources can be downloaded directly from the git repository or from a tarball. Tarballs are available at the release page, for latest you can use this [link](https://github.com/e2guardian/e2guardian/releases/latest).

### Selecting a git branch to compile
If you are trying to compile a specific version or test the dev version, you should be cloning the git repository and then use whatever target branch is appropriate for your task. So for example if you are interested in the dev branch, at the time of speaking,that would be [v5develop](https://github.com/e2guardian/e2guardian/tree/v5develop) or to compile the new 5.2 release that would be [v5.2](https://github.com/e2guardian/e2guardian/tree/v5.2).

Steps:
* git clone https://github.com/e2guardian/e2guardian.git
* cd e2guardian
* git branch -a (to list all the branches. Note _master_ will have a * next to it indicating it's the selected branch)
* git checkout v5.2 (if you wanted to compile the 5.2 release)
* git branch -a (to confirm that you have v5.2 branch selected, again look for the * next to it)

Done. Enjoy compiling.

## Compile E2G

1. get the sources code either by downloading a tar from the [releases page](https://github.com/e2guardian/e2guardian/releases) or by cloning the repository ( git clone https://github.com/e2guardian/e2guardian.git )
2. cd into the e2guardian directory
3. run ./autogen.sh
4. ./configure  '--prefix=/usr' '--enable-clamd=yes' '--with-proxyuser=e2guardian' '--with-proxygroup=e2guardian' '--sysconfdir=/etc' '--localstatedir=/var' '--enable-icap=yes' '--enable-commandline=yes' '--enable-email=yes' '--enable-ntlm=yes' '--mandir=${prefix}/share/man' '--infodir=${prefix}/share/info' '--enable-pcre=yes' '--enable-sslmitm=yes' 'CPPFLAGS=-mno-sse2 -g -O2' 
5. run _make_ , this will compile e2guardian
6. run _make install_ to install the e2guardian binaries

That's it, you should now have a working e2guardian binary.

## Get it running
At this point you have a working binary, but without a few more touches it won't actually start. Per settings above, e2g has been configured to run as the user e2guardian. If the user is absent on your system e2g won't start. How to create a new user is beyond the scope of this doc, but be sure to do so or change the config options above and recompile.

Furthermore by default e2g will try to log to /var/log/e2guardian/access.log . That directory won't exist so you need to create it.

## Additional tidbits
If you want e2g to start at boot see the _data/scripts_ directory in the repository. You may also want to install the logrotate config file so that your logs will be rotated.