## Upgrade Procedure

**Warning**

This procedure has been validated to upgrade nodes running ESGF 1.4 or higher. Nodes running ESGF 1.3 or lower should be aware the upgrade might fail. It is recommended for this kind of nodes to backup before upgrade and be prepared to roll back. The ESGF 1.7.0 installation from scratch is validated and would be the solution in this case.

**Unix User**

    root or esg-user with sudo permissions

**Prerequisites**

Install gcc-gfortran

     yum install gcc-gfortran

If exists, remove UVCDAT manually 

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

Use script instead of tee to log the installation. tee can cause configuration files corruption. Make sure you specify  the type without square bracket or pipe.