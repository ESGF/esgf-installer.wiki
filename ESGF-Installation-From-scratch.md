## New and returning installations

Regardless of whether you have installed and administered an ESGF node previously, please read the following document on ESGF policies, as this should influence what type of installation you should do:

http://esgf.llnl.gov/media/pdf/ESGF-Policies-and-Guidelines-V1.0.pdf


## Installation Procedure

**Platform**

RHEL6; CentOS6; Scientific Linux 6

**Selinux**

selinux needs to be set to Disabled. This can be done by ensuring that the line `SELINUX=disabled` is present and uncommented in the `/etc/sysconfig/selinux` file. To confirm, reboot the machine and run `getenforce`; the output should be `Disabled`.

**Unix User**

You must be root or effectively root to run this program, prefixing the command with sudo will not allow the use of needed environment variables! If you must use sudo, do so only to become root proper then source your user's .[bash]rc file so that root has its environment set accordingly!  Or you can more simply become root using sudo's "-s" flag.

**Prerequisites**

* Ports to open: 80, 443, (GridFTP: 2811, 50000-51000), (MyProxy: 7512)
* During the installation process, you'll be asked for a globus username and password. You'll need to sign up for a globusonline account beforehand, and provide the username and password when asked for it. You can sign up for an account at [https://www.globus.org/SignUp](https://www.globus.org/SignUp)

One way to clear previous installations is via the [esg-purge.sh](https://github.com/ESGF/esgf-installer/blob/master/esg-purge.sh) script.  For example, to do a full uninstall (don't forget to exit the root shell afterwards in order to drop remaining ESGF-related environment variables and functions, before starting the new install):
    
    cd /usr/local/bin
    source /usr/local/bin/esg-purge.sh && esg-purge all
    
**Download and Execute the Bootstrap Script**

First of all:

    script -a install.log # don't forget to issue exit at the end of the installation. 
    cd /usr/local/bin

To setup a 'devel' install 
 
    wget -O esg-bootstrap http://distrib-coffee.ipsl.jussieu.fr/pub/esgf/dist/devel/2.6/2/esgf-installer/esg-bootstrap --no-check-certificate  
    chmod 555 esg-bootstrap  
    ./esg-bootstrap --devel   
 
To setup a 'master' install [FIXME]      
 
    wget -O esg-bootstrap http://distrib-coffee.ipsl.jussieu.fr/pub/esgf/dist/2.6/2/esgf-installer/esg-bootstrap --no-check-certificate  
    chmod 555 esg-bootstrap  
    ./esg-bootstrap    

**Check Installer Script Version**

    esg-node --version
    Version: v2.6.2-devel-release
    Release: Asgard
    Earth Systems Grid Federation (http://esgf.llnl.gov)
    ESGF Node Installation Script

**Start the installation process**

    esg-node --set-type [data|compute|idp|index|all]
    esg-node --install

Use script instead of tee to log the installation. tee can cause configuration files corruption. Make sure you specify  the type without square bracket or pipe.

    Please select the ESGF distribution mirror for this installation (fastest to slowest): 
	-------------------------------------------
	 [1] http://distrib-coffee.ipsl.jussieu.fr/pub/esgf 
	 [2] http://dist.ceda.ac.uk/esgf 
	 [3] http://esg-dn2.nsc.liu.se/esgf 
	 [4] http://aims1.llnl.gov/esgf 
	-------------------------------------------
**Some other notes**

  If you plan to publish CMIP6 data make sure you answer Y to the question regarding that (not a default).

  Most sites should automatically "peer with supernode" (this is Node Manager module specific).  Exceptions are the several Tier 1 sites yet to install their supernode (answer N)  which should run n the index node at LLNL, JPL, CEDA, DKRZ, and IPSL. 

  Tier 1 IDP only - We encourage all sites to deploy the SLCS service so please answer Y.

**Post installation**

* Required to restart the node after installing: esg-node restart
