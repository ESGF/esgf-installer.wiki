## Upgrade Procedure

**Unix User**

    root or esg-user with sudo permissions

**Prerequisites**

Remove UVCDAT manually

    rm -Rf /usr/local/uvcdat/
    rm -Rf /usr/local/src/esgf/workbench/esg/uvcdat*
    grep -v CDAT_HOME /etc/esg.env > /tmp/esg.env; mv /etc/esg.env /tmp/esg.env.backup; mv /tmp/esg.env /etc/esg.env

**Stop the Node**

    cd /usr/local/bin
    esg-node stop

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