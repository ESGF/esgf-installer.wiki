If you are running a data/compute node, download this:  
http://distrib-coffee.ipsl.jussieu.fr/pub/esgf/dist/ESGF-certreq.tgz  

If you are running an index node, download these:  
http://distrib-coffee.ipsl.jussieu.fr/pub/esgf/dist/ESGF-certreq.tgz  
http://distrib-coffee.ipsl.jussieu.fr/pub/esgf/dist/ESGF-careq.tgz  

The md5sums for the above mentioned tarballs are these:  
http://distrib-coffee.ipsl.jussieu.fr/pub/esgf/dist/ESGF-certreq.md5  
http://distrib-coffee.ipsl.jussieu.fr/pub/esgf/dist/ESGF-careq.md5 

Instructions to generate the CSRs (also present in the scripts themselves)  

	For index nodes 
		tar -xf ESGF-certreq.tgz  
		tar -xf ESGF-careq.tgz 
		cd esgf-certreq  
		./esgf-certreq [fqdn]
		cd ../esgf-careq
		./esgf-careq [fqdn]

	For data and compute nodes (no index)  
		tar -xf ESGF-certreq.tgz  
		cd esgf-certreq  
		./esgf-certreq [fqdn]


	For test-federation certificates, tar all the generated .csr files and email them to Nicolas Carenton <ncarenton@ipsl.jussiue.fr>.    
	For production certificates, tar all the .csr files and email them to Prashanth Dwarakanath <pchengi@nsc.liu.se> or Nicolas Carenton <ncarenton@ipsl.jussiue.fr>	

Instructions for certificate installation  
 
	Globus certificates  
		Simply rename the certificate and key files as hostcert.pem and hostkey.pem and drop them in /etc/grid-security-certificates directory on the ESGF node.  
		Restart esg-node  

	Tomcat  
		esg-node --install-keypair <certfile> <keyfile>  
		You'll be prompted for the chain file. If signed by Prashanth, specify /etc/grid-security/certificates/02e7f0f4.0. If signed by Nicolas, specify /etc/grid-security/certificates/9d0a75f2.0  
		Restart esg-node  

	SimpleCA  
		Copy the keyfile as /root/.globus/simpleCA/private/cakey.pem  
		Copy the signed certificate as /root/.globus/simpleCA/cacert.pem  
		Copy the globus_simple_ca_xxx_setup-0.tar.gz file, as it is, to /root/.globus/simpleCA directory.  
		Ensure that the /etc/myproxy-server.conf file has the following line:  
			certificate_issuer_subca_certfile /root/.globus/simpleCA/cacert.pem  
		Restart esg-node  
