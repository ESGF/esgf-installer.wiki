## Installation Procedure

**Unix User**

    root or esg-user with sudo permissions


**Prerequisites**

Make sure epel repository is enabled and rpmforge is disabled, then run

    yum install autoconf automake bison file flex gcc gcc-c++ gettext-devel libtool uuid-devel libuuid-devel libxml2 libxml2-devel libxslt libxslt-devel lsof make openssl-devel pam-devel pax readline-devel tk-devel wget zlib-devel perl-Archive-Tar perl-XML-Parser libX11-devel libtool-ltdl-devel e2fsprogs-devel.x86_64 gcc-gfortran libicu-devel.x86_64 libgtextutils-devel.x86_64 *ExtUtils*


**Download and execute the bootstrapscript**

    cd /usr/local/bin
    wget -O esg-bootstrap  https://raw.github.com/ESGF/esgf-dist/master/installer/[master|devel]/esg-bootstrap
    esg-bootstrap [--devel]



**Check ESGF version**

    esg-node --version
    [VERIFIED]
    Version: v1.6.2-bushwick_myrtle-release-master
    Release: bushwick_myrtle
    Earth Systems Grid Federation (http://esgf.org)
    ESGF Node Installation Script

**Start the installation process**

    script -a -c "esg-node --type [data/compute/idp/index/all] --install" /tmp/esgf_install.log

Use script instead of tee to log the installation. tee can cause configuration files corruption.
