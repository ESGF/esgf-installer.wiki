## Installation Procedure

**Platform**

RHEL5; RHEL6; CentOS5; CentOS6

**Unix User**

    root or esg-user with sudo permissions


**Prerequisites**

Make sure epel repository is enabled and rpmforge is disabled, then run

    yum install autoconf automake bison file flex gcc gcc-c++ gettext-devel libtool uuid-devel libuuid-devel libxml2 libxml2-devel libxslt libxslt-devel lsof make openssl-devel pam-devel pax readline-devel tk-devel wget zlib-devel perl-Archive-Tar perl-XML-Parser libX11-devel libtool-ltdl-devel e2fsprogs-devel.x86_64 gcc-gfortran libicu-devel.x86_64 libgtextutils-devel.x86_64 *ExtUtils*


**Download and Execute the Bootstrap Script**

    cd /usr/local/bin
    wget -O esg-bootstrap  https://raw.github.com/ESGF/esgf-dist/master/installer/master/esg-bootstrap --no-check-certificate
    chmod 555 esg-bootstrap
    esg-bootstrap

**Check Installer Script Version**

    esg-node --version
    Version: v1.7.0-phoenix-release-master
    Release: phoenix
    Earth Systems Grid Federation (http://esgf.org)
    ESGF Node Installation Script

**Start the installation process**

    script -a -c "esg-node --type [data|compute|idp|index|all] --install" /tmp/esgf_install.log

Use script instead of tee to log the installation. tee can cause configuration files corruption.
