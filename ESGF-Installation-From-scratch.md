## Installation Procedure

**Platform**

RHEL5; RHEL6; CentOS5; CentOS6

**Unix User**

You must be root or effectively root to run this program, prefixing the command with sudo will not allow the use of needed environment variables! If you must use sudo, do so only to become root proper then source your user's .[bash]rc file so that root has its envronment set accordingly!  Or you can more simply become root using sudo's "-s" flag.

**Prerequisites**

Make sure epel repository is enabled:

CentOS5

    wget http://download.fedoraproject.org/pub/epel/5/x86_64/epel-release-5-4.noarch.rpm
    sudo rpm -Uvh epel-release-5*.rpm

CentOS6

    wget http://download.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
    sudo rpm -Uvh epel-release-6*.rpm

then run:

    yum install sqlite-devel freetype-devel git curl-devel autoconf automake bison file flex gcc gcc-c++ gettext-devel libtool uuid-devel libuuid-devel libxml2 libxml2-devel libxslt libxslt-devel lsof make openssl-devel pam-devel pax readline-devel tk-devel wget zlib-devel perl-Archive-Tar perl-XML-Parser libX11-devel libtool-ltdl-devel e2fsprogs-devel.x86_64 gcc-gfortran libicu-devel.x86_64 libgtextutils-devel.x86_64 *ExtUtils*


**Download and Execute the Bootstrap Script**

    cd /usr/local/bin
    wget -O esg-bootstrap http://distrib-coffee.ipsl.jussieu.fr/pub/esgf/dist/esgf-installer/1.7/esg-bootstrap --no-check-certificate
    chmod 555 esg-bootstrap
    ./esg-bootstrap


**Check Installer Script Version**

    esg-node --version
    Version: v1.7.2-phoenix-release-master
    Release: phoenix
    Earth Systems Grid Federation (http://esgf.org)
    ESGF Node Installation Script

**Start the installation process**

    script -a -c "./esg-node --type [data|compute|idp|index|all] --install" /tmp/esgf_install.log

Use script instead of tee to log the installation. tee can cause configuration files corruption. Make sure you specify  the type without square bracket or pipe.

**Primary Configuration**

    Please select the ESGF distribution mirror for this installation (fastest to slowest):
        -------------------------------------------
         [1] http://distrib-coffee.ipsl.jussieu.fr/pub/esgf/dist
         [2] http://dist.ceda.ac.uk/esgf/dist
        -------------------------------------------


    Are you ready to begin the installation? [Y/n] Y

Select public IP address

    Configured host IP address does not match available IPs...
    Detected multiple IP addresses bound to this host...
    Please select the IP address to use for this installation
    -------------------------------------------
    [0] : 134.157.179.48
    [1] : 172.20.3.43
    -------------------------------------------
    select [] > 0
    selected address -> 134.157.179.48
    (data node type selected)

    -------------------------------------------------------
    Welcome to the ESGF Node installation program! :-)

Enter FQDN

    What is the fully qualified domain name of this node? [vesgdev-data.ipsl.jussieu.fr]: vesg.ipsl.fr

Enter Organization

    What is the name of your organization? [ipsl]: ipsl

Enter node short name

    Please give this node a "short" name: []: vesg

Enter node long name

    Please give this node a more descriptive "long" name []: IPSL_Data_Node

Enter namespace

    What is the namespace to use for this node? (set to your reverse fqdn - Ex: "gov.llnl") [fr.jussieu.ipsl]: fr.jussieu.ipsl

Enter peer group (esgf-test or esgf-prod. Example with esgf-test)

    What peer group(s) will this node participate in? (esgf-test|esgf-prod) [esgf-test]: esgf-test

Enter default peer (vesgint-idx.ipsl.jussieu.fr for test or pcmdi9.llnl.gov for production)

    What is the default peer to this node? (esgf-test=vesgint-idx.ipsl.jussieu.fr|esgf-prod=pcmdi9.llnl.gov) [vesgint-idx.ipsl.jussieu.fr]: vesgint-idx.ipsl.jussieu.fr

Enter index peer (vesgint-idx.ipsl.jussieu for test or pcmdi9.llnl.gov for production)

    What is the hostname of the node do you plan to publish to? (esgf-test=vesgint-idx.ipsl.jussieu.fr|esgf-prod=pcmdi9.llnl.gov) [vesgint-idx.ipsl.jussieu.fr]: vesgint-idx.ipsl.jussieu.fr

Enter support mail address
    What email address should notifications be sent as? []: support@ipsl.fr

DB external

    Is the database external to this node? [y/N]: N

DB connection string

    Please enter the database connection string...
    (form: postgresql://[username]@[host]:[port]/esgcet)
    What is the database connection string? [postgresql://dbsuper@localhost:5432/esgcet]: postgresql://dbsuper@localhost:5432/esgcet
    entered: postgresql://dbsuper@localhost:5432/esgcet

DB low priv account

    What is the (low priv) db account for publisher? [esgcet]: esgcet

DB publisher connection string

    db publisher connection string = [postgresql://esgcet@localhost:5432/esgcet]: [postgresql://esgcet@localhost:5432/esgcet


Installation process continues...


Note that the install process can be restarted in the same way if it gets interrupted (e.g. due to a connection problem):

    script -a -c "./esg-node --type [data|compute|idp|index|all] --install" /tmp/esgf_install.log

After the installation successfully completes, restart the node to get all the services running:

    ./esg-node restart

Then try some of the post-installation test to verify everything is working (https://github.com/ESGF/esgf-installer/wiki/ESGF-Post-Installation-Tests)

**Troubleshooting**

If you encounter errors during the installation process, here are some issues to check:

Are you having connection or firewall problems?

Did you run into one of the Installer Known Issues (https://github.com/ESGF/esgf-installer/wiki/ESGF-Installer-Known-Issues)?

Does the error seem to be related to one of the prerequisite packages listed above? Perhaps one of its configuration files got corrupted. Try reinstallng the offending package:

     yum reinstall [offending package]

If all else fails, consider doing a full uninstall (https://github.com/ESGF/esgf-installer/wiki/ESGF-Full-Uninstall), reboot your computer, and reinstall all prerequisites:

     yum reinstall git curl-devel autoconf automake bison file flex gcc gcc-c++ gettext-devel libtool uuid-devel libuuid-devel libxml2 libxml2-devel libxslt libxslt-devel lsof make openssl-devel pam-devel pax readline-devel tk-devel wget zlib-devel perl-Archive-Tar perl-XML-Parser libX11-devel libtool-ltdl-devel e2fsprogs-devel.x86_64 gcc-gfortran libicu-devel.x86_64 libgtextutils-devel.x86_64 *ExtUtils*