**CSR generation and certificate installation for production nodes**

For production ESGF nodes, follow instructions listed here:  
[ CSR generation and certificate installation for production nodes](https://github.com/ESGF/esgf-installer.wiki/ESGF-CSR-and-Certificate-Installation-for-production-nodes)  

For test federation notes, follow instructions listed further on this page  

**Prerequisites**

     mkdir /etc/grid-security/workdir
     cp /esg/config/tomcat/hostkey.pem /etc/grid-security/workdir

**CSR Creation (for esgf-test fed; vesgint-idx.ipsl.jussieu.fr CA as an example)**

     cd /etc/grid-security/workdir
     wget -O localopenssl.cnf  http://distrib-coffee.ipsl.jussieu.fr/pub/esgf/dist/certs/localopenssl.cnf
     openssl req -new -config localopenssl.cnf -subj /O=Grid/OU=GlobusTest/OU=simpleCA-vesgint-idx.ipsl.jussieu.fr/CN=my_node.my_institute.my_country -multivalue-rdn -key hostkey.pem -out my_node.my_institute.my_country.csr

**Check the CSR and send it to CA for signing**

     openssl req -text -in my_node.my_institute.my_country.csr


**Install host certificate sent back by CA**

     scp my_node.my_institute.my_country.signed.pem root@my_node.my_institute.my_country:/etc/grid-security/hostcert.pem


**Install CA certificate sent back by CA**

     scp cacert.pem root@my_node.my_institute.my_country:/tmp

**Install key pair**

     [root@esgf]# cd /etc/grid-security/
     [root@esgf]# esg-node --install-keypair hostcert.pem workdir/hostkey.pem
     private key = hostkey.pem
     public cert = hostcert.pem
     keystore name  = /esg/config/tomcat/keystore-tomcat
     keystore alias = my_esgf_node

     Please set the password for this keystore   : 
     Please re-enter the password for this keystore: 

     truststore_name = /esg/config/tomcat/esg-truststore.ts
     Please enter your Certificate Athority's certificate chain file(s): [if in doubt: http://pcmdi6.llnl.gov/cacert.pem] 
     [enter each cert file/url press return, press return with blank entry when done]

     certfile> /tmp/cacert.pem 
     certfile> 

     Keystore name : /esg/config/tomcat/keystore-tomcat
     Keystore alias: my_esgf_node
     Store password: 
     Private key   : hostkey.pem
     Certificates...
       Signed Cert -------> hostcert.pem
       Root Cert   -------> /tmp/cacert.pem

     checking that key pair is congruent... [OK] a9bfad6dc08cc070c317f31aa237d9b8

     Is the above information correct? [Y/n] Y
     creating keystore... [OK]
     clearing keystore... [OK]
     converting private key... [OK]
     checking that chain is valid... [OK]

     Constructing new keystore content... /usr/local/bin/esg-node: line 4220: extkeytool: command not found
     Hmmm... Cannot find extkeytool... :-( Let me get it for you! :-)  [one moment please...]
     bin/
     bin/extkeytool
     bin/metadatatool
     lib/
     lib/bcprov-jdk14-117.jar
     lib/commons-logging-1.03.jar
     lib/endorsed/
     lib/endorsed/dom.jar
     lib/endorsed/jaxp-api.jar
     lib/endorsed/sax.jar
     lib/endorsed/xalan.jar
     lib/endorsed/xercesImpl.jar
     lib/jargs-0.4.jar
     lib/log4j-1.2.5.jar
     lib/opensaml-1.1.jar
     lib/shib-util.jar
     lib/xmlsec-20050514.jar
     NOW... let's retry building your new keystore....
     EXTKEYTOOL_HOME: /esg/tools/idptools
     Key import successful.
     [OK]

     How do things look?
     Owner: CN=my_node.my_institute.my_country, OU=simpleCA-esgf-node.ipsl.fr, OU=GlobusTest, O=Grid
     Issuer: CN=Globus Simple CA, OU=simpleCA-esgf-node.ipsl.fr, OU=GlobusTest, O=Grid
     Serial number: b91
	 MD5:  D0:28:2E:64:3B:B2:B5:81:5E:0A:CC:2F:DC:64:BD:62
	 SHA1: 20:BF:90:B3:3F:21:82:4F:5D:DA:46:19:23:F2:36:85:88:E7:F3:01
     Owner: CN=Globus Simple CA, OU=simpleCA-esgf-node.ipsl.fr, OU=GlobusTest, O=Grid
     Issuer: CN=Globus Simple CA, OU=simpleCA-esgf-node.ipsl.fr, OU=GlobusTest, O=Grid
     Serial number: ea29c2eba9293358
	 MD5:  0B:B0:A3:56:F6:A7:C7:32:7E:35:B5:B9:E3:BB:CD:26
	 SHA1: 06:09:9B:CC:B6:70:6F:3E:59:00:34:B9:FA:0A:BA:87:0B:F1:16:10

     Mmmm, freshly baked keystore!
     If Everything looks good... then replace your current tomcat keystore with /esg/config/tomcat/keystore-tomcat, if necessary.
     Don't forget to change your tomcat's server.xml entry accordingly :-)
     Remember: Keep your private key hostkey.pem and signed cert hostcert.pem in a safe place!!!

     Is the above information correct? [Y/n] Y
     `/esg/config/tomcat/my_node.my_institute.my_country-esg-node.pem' -> `/esg/config/tomcat/my_node.my_institute.my_country-esg-node.pem.old'
     `hostcert.pem' -> `/esg/config/tomcat/my_node.my_institute.my_country-esg-node.pem'
     `/esg/config/tomcat/esg-truststore.ts' -> `/esg/config/tomcat/esg-truststore.ts.bak'

     (Re)building truststore from esg certificates... [/esg/config/tomcat/esg-truststore.ts]
     `/usr/local/java/jre/lib/security/cacerts' -> `/esg/config/tomcat/esg-truststore.ts'
     /etc/grid-security/certificates/81b9768f.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/542ea116.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/7ed47087.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/230344cb.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/3bb68158.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/aaa0e946.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/1445ed77.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/76ac75a5.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/6d330c32.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/ff783690.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/ffc3d59b.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/0119347c.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/72fa7371.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/52440ff8.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/b1159c4c.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/594f1775.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/5de29f67.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/01bba7cf.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/7e0370f0.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/1ec4d31a.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/2f2c2f7c.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/f237c66a.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/69105f4f.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/1e12d831.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/219d9499.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/4f654c5b.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/4d241d64.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/8722d9d5.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/c331edde.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/6425fbc5.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/3a31e34d.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/1c3f2ca8.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/e826269a.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/1d1427de.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/0084963c.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/272a3167.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/5e86c86b.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/9df51c42.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/746ef087.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/99b0865c.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/3513523f.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/97552d04.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/b204d74a.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/cf22df3a.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/d1b603c3.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/42a8256f.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/782eb491.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/4e18c148.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/530f7122.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/9d0a75f2.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/facacbc6.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/6e5da70c.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/de6347de.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/f081611a.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/685ca547.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/48fa1782.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/157753a5.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/563d35fe.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/e922526b.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/7c60f3f7.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/d9be2151.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/ece35fd4.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/7162f3c9.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/8c1c0f44.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/9490b52e.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/993715d8.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/246d7a36.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/2fafbae8.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/e99b1c0a.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/bc3f2570.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/812e17de.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/46117fcc.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/f18deb20.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/12d0da68.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/49929bb3.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/2d96ae6d.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/faa5efcb.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/ae9c66bf.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/6107e209.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/f131b364.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/c4949a23.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/d2f4a5b9.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/244b5494.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/241a8801.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/dfc28aa6.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/cbf06781.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/b13cc6df.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/3c58f906.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/439ce3f7.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/971d4d32.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/96e2ef2f.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/053e3ae0.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/5f89743a.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/7395b665.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/02b2d53d.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/642655f7.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/d1f1d944.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/06c34218.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/44529084.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/7cef5492.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/1d552c87.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/7d77b8c9.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/da195528.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/159117b6.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/eb99629b.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/399e7759.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/0d66c1c3.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/98ef0ee5.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/5b4355a9.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/6a02221a.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/02e7f0f4.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/598630ad.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/578d5c04.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/dd6acc3f.0 ->   + Certificate was added to keystore
     /etc/grid-security/certificates/25552524.0 ->   + Certificate was added to keystore
     Sync'ing /esg/config/tomcat/esg-truststore.ts with /usr/local/java/jre/lib/security/jssecacerts ... [OK]
     ...done

     Oo.:-)
     [OK]
     Re-Integrating keystore's certificate into truststore.... 
     Extracting keystore's certificate... Certificate stored in file </esg/config/tomcat/keystore-tomcat.cer>
     [OK]
     Importing keystore's certificate into truststore... 
     Certificate was added to keystore
     [Storing /esg/config/tomcat/esg-truststore.ts]
     [OK]
     Sync'ing /esg/config/tomcat/esg-truststore.ts with /usr/local/java/jre/lib/security/jssecacerts ... [OK]
     cleaning up after ourselves... removed `/esg/config/tomcat/keystore-tomcat.cer'
     [OK]
     Please restart this node for keys to take effect: "/usr/local/bin/esg-node restart"

**Restart ESG node**

     esg-node restart
