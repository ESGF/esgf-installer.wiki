### ESGF 2.3.8 - Released - May 25 2016



ESGF 2.3.x Release Note and Manifests
Skip to end of metadata
Created by pchengi, last modified on Jun 08, 2016 Go to start of metadata
CoG : 
Updated to version 3.5.2
Updated Globus dependencies to Oauth2 client, removed dependency form Globus Nexus
Disallowed use of quotes in user passwords
All Node Users page redesigned.
Logging membership actions
New USE_CAPTCHA setting to enable creation of user accounts during testing
Modifications to search UI to allow selection of facet values that contain "(...,...)" expressions
Full release notes and known bugs available here: https://www.earthsystemcog.org/projects/cog/releases_3_series
Search:
Updated to version 4.8.2
Remove dependency on facets.properties, query list of shards with Luke handler instead
Support for querying facets that contain "(...,...)" expressions
Prototype support for atomic updates to Solr index, with proper authorization
Publisher:
Updated to version 2.15.1
Adds Globus urls to file service
support for BaseJumper urls (for use when service is released)
Basic list facet split functionality
esgunpublish supports --no-thredds-reinit

Installer: 
Makes apache configuration version checks mandatory at startup and upgrade. 
Prerequisites for upgrading older version: ESGF version 2.2.3. Older versions cannot upgrade directly to 2.2.4.

Globus: 
Build-time dependencies (ivy)  
/cache/edu.ucar/opendap/jars/opendap-2.2.2.jar  
./cache/avalon-framework/avalon-framework/jars/avalon-framework-4.1.3.jar  
./cache/avalon-framework/avalon-framework/jars/avalon-framework-4.1.5.jar
./cache/xalan/xalan/jars/xalan-2.7.2.jar
./cache/xalan/serializer/jars/serializer-2.9.1.jar
./cache/org.slf4j/jcl-over-slf4j/jars/jcl-over-slf4j-1.6.4.jar
./cache/org.slf4j/slf4j-api/jars/slf4j-api-1.7.12.jar
./cache/org.slf4j/slf4j-api/jars/slf4j-api-1.6.4.jar
./cache/org.slf4j/slf4j-api/jars/slf4j-api-1.6.1.jar
./cache/org.slf4j/slf4j-log4j12/jars/slf4j-log4j12-1.6.4.jar
./cache/org.slf4j/slf4j-log4j12/jars/slf4j-log4j12-1.6.1.jar
./cache/postgresql/postgresql/jars/postgresql-8.4-703.jdbc3.jar
./cache/commons-io/commons-io/jars/commons-io-2.5.jar
./cache/commons-io/commons-io/jars/commons-io-2.4.jar
./cache/org.osgi/org.osgi.compendium/jars/org.osgi.compendium-4.2.0.jar
./cache/org.osgi/org.osgi.core/jars/org.osgi.core-4.2.0.jar
./cache/findbugs/findbugs/jars/findbugs-1.0.0.jar
./cache/findbugs/coreplugin/jars/coreplugin-1.0.0.jar
./cache/findbugs/bcel/jars/bcel-5.1.jar
./cache/findbugs/findbugsGUI/jars/findbugsGUI-1.0.0.jar
./cache/findbugs/annotations/jars/annotations-1.0.0.jar
./cache/findbugs/findbugs-ant/jars/findbugs-ant-1.0.0.jar
./cache/org.apache.solr/solr-core/jars/solr-core-1.4.0.jar
./cache/org.apache.solr/solr-commons-csv/jars/solr-commons-csv-1.4.0.jar
./cache/org.apache.solr/solr-solrj/jars/solr-solrj-1.4.0.jar
./cache/jline/jline/jars/jline-0.9.94.jar
./cache/jline/jline/sources/jline-0.9.94-sources.jar
./cache/commons-logging/commons-logging/jars/commons-logging-1.2.jar
./cache/commons-logging/commons-logging/jars/commons-logging-1.1.1.jar
./cache/commons-logging/commons-logging/javadocs/commons-logging-1.1.1-javadoc.jar
./cache/commons-logging/commons-logging/sources/commons-logging-1.1.1-sources.jar
./cache/org.joda/joda-convert/jars/joda-convert-1.1.jar
./cache/net.sourceforge.cobertura/cobertura/jars/cobertura-1.9.4.jar
./cache/net.sourceforge.cobertura/cobertura/javadocs/cobertura-1.9.4-javadoc.jar
./cache/net.sourceforge.cobertura/cobertura/sources/cobertura-1.9.4-sources.jar
./cache/org.apache.cxf/cxf-core/bundles/cxf-core-3.1.4.jar
./cache/org.apache.cxf/cxf-rt-frontend-jaxrs/bundles/cxf-rt-frontend-jaxrs-3.1.4.jar
./cache/org.apache.cxf/cxf-rt-transports-http/bundles/cxf-rt-transports-http-3.1.4.jar
./cache/org.springframework/spring-core/jars/spring-core-4.2.3.RELEASE.jar
./cache/org.springframework/spring-context-support/jars/spring-context-support-4.2.3.RELEASE.jar
./cache/org.springframework/spring-tx/jars/spring-tx-4.2.3.RELEASE.jar
./cache/org.springframework/spring-aop/jars/spring-aop-4.2.3.RELEASE.jar
./cache/org.springframework/spring-web/jars/spring-web-4.2.3.RELEASE.jar
./cache/org.springframework/spring-webmvc/jars/spring-webmvc-4.2.3.RELEASE.jar
./cache/org.springframework/spring-expression/jars/spring-expression-4.2.3.RELEASE.jar
./cache/org.springframework/spring-jdbc/jars/spring-jdbc-4.2.2.RELEASE.jar
./cache/org.springframework/spring-beans/jars/spring-beans-4.2.3.RELEASE.jar
./cache/org.springframework/spring-context/jars/spring-context-4.2.3.RELEASE.jar
./cache/bcel/bcel/jars/bcel-5.1.jar
./cache/joda-time/joda-time/jars/joda-time-2.0.jar
./cache/oro/oro/jars/oro-2.0.8.jar
./cache/javax.servlet/servlet-api/jars/servlet-api-2.5.jar
./cache/javax.servlet/servlet-api/jars/servlet-api-2.3.jar
./cache/javax.servlet/javax.servlet-api/jars/javax.servlet-api-3.1.0.jar
./cache/javax.servlet/javax.servlet-api/jars/javax.servlet-api-3.0.1.jar
./cache/javax.servlet/javax.servlet-api/javadocs/javax.servlet-api-3.0.1-javadoc.jar
./cache/javax.servlet/javax.servlet-api/sources/javax.servlet-api-3.0.1-sources.jar
./cache/org.freemarker/freemarker/jars/freemarker-2.3.23.jar
./cache/stax/stax-api/jars/stax-api-1.0.1.jar
./cache/org.openid4java/openid4java-nodeps/jars/openid4java-nodeps-0.9.6.jar
./cache/org.openid4java/openid4java/jars/openid4java-0.9.6.jar
./cache/commons-jelly/commons-jelly-tags-log/jars/commons-jelly-tags-log-1.0.jar
./cache/javax.mail/mail/jars/mail-1.4.4.jar
./cache/javax.mail/mail/jars/mail-1.4.3.jar
./cache/javax.mail/mail/sources/mail-1.4.4-sources.jar
./cache/regexp/regexp/jars/regexp-1.2.jar
./cache/org.apache.struts/struts2-core/jars/struts2-core-2.3.28.1.jar
./cache/org.apache.struts/struts2-json-plugin/jars/struts2-json-plugin-2.3.28.1.jar
./cache/commons-dbutils/commons-dbutils/jars/commons-dbutils-1.3.jar
./cache/commons-dbutils/commons-dbutils/javadocs/commons-dbutils-1.3-javadoc.jar
./cache/commons-dbutils/commons-dbutils/sources/commons-dbutils-1.3-sources.jar
./cache/commons-beanutils/commons-beanutils/jars/commons-beanutils-1.9.2.jar
./cache/ognl/ognl/jars/ognl-3.1.4.jar
./cache/org.apache.aries.quiesce/org.apache.aries.quiesce.api/bundles/org.apache.aries.quiesce.api-1.0.0.jar
./cache/javax.el/el-api/jars/el-api-1.0.jar
./cache/org.apache.aries/org.apache.aries.util/bundles/org.apache.aries.util-1.0.0.jar
./cache/commons-codec/commons-codec/jars/commons-codec-1.4.jar
./cache/commons-codec/commons-codec/jars/commons-codec-1.9.jar
./cache/commons-codec/commons-codec/javadocs/commons-codec-1.4-javadoc.jar
./cache/commons-codec/commons-codec/sources/commons-codec-1.4-sources.jar
./cache/com.ibm.icu/icu4j/jars/icu4j-2.6.1.jar
./cache/javax.annotation/javax.annotation-api/jars/javax.annotation-api-1.2.jar
./cache/javax.activation/activation/jars/activation-1.1.jar
./cache/cobertura/cobertura/jars/cobertura-1.8.jar
./cache/edu.ucar.unidata/tds/jars/tds-4.1.jar
./cache/org.apache.openejb/javaee-api/jars/javaee-api-5.0-2.jar
./cache/net.sourceforge.nekohtml/nekohtml/jars/nekohtml-1.9.20.jar
./cache/org.opensaml/xmltooling/jars/xmltooling-1.2.2.jar
./cache/org.opensaml/opensaml/jars/opensaml-2.3.2.jar
./cache/org.opensaml/openws/jars/openws-1.3.1.jar
./cache/org.opensaml/XSGroupRole/jars/XSGroupRole-1.0.0.jar
./cache/org.jdom/jdom/jars/jdom-1.1.jar
./cache/org.jdom/jdom/jars/jdom-2.0.2.jar
./cache/org.jdom/jaxen-core/jars/jaxen-core-1.0-FCS.jar
./cache/org.jdom/jaxen-jdom/jars/jaxen-jdom-1.0-FCS.jar
./cache/org.jdom/saxpath/jars/saxpath-1.0-FCS.jar
./cache/org.apache.struts.xwork/xwork-core/jars/xwork-core-2.3.28.1.jar
./cache/org.apache.ws.xmlschema/xmlschema-core/bundles/xmlschema-core-2.2.1.jar
./cache/org.apache.aries.proxy/org.apache.aries.proxy.api/bundles/org.apache.aries.proxy.api-1.0.0.jar
./cache/commons-digester/commons-digester/jars/commons-digester-2.0.jar
./cache/jdom/jdom/jars/jdom-1.0.jar
./cache/commons-lang/commons-lang/jars/commons-lang-2.5.jar
./cache/commons-lang/commons-lang/javadocs/commons-lang-2.5-javadoc.jar
./cache/commons-lang/commons-lang/sources/commons-lang-2.5-sources.jar
./cache/org.codehaus.woodstox/woodstox-core-asl/jars/woodstox-core-asl-4.4.1.jar
./cache/org.codehaus.woodstox/stax2-api/bundles/stax2-api-3.1.4.jar
./cache/org.codehaus.woodstox/wstx-asl/jars/wstx-asl-3.2.7.jar
./cache/org.apache.httpcomponents/httpclient/jars/httpclient-4.5.1.jar
./cache/org.apache.httpcomponents/httpcore/jars/httpcore-4.4.3.jar
./cache/log4j/log4j/jars/log4j-1.2.14.jar
./cache/log4j/log4j/sources/log4j-1.2.14-sources.jar
./cache/log4j/log4j/bundles/log4j-1.2.17.jar
./cache/xerces/xercesImpl/jars/xercesImpl-2.9.1.jar
./cache/xerces/xercesImpl/jars/xercesImpl-2.10.0.jar
./cache/xerces/xmlParserAPIs/jars/xmlParserAPIs-2.6.1.jar
./cache/xerces/xmlParserAPIs/jars/xmlParserAPIs-2.6.2.jar
./cache/backport-util-concurrent/backport-util-concurrent/jars/backport-util-concurrent-3.1.jar
./cache/net.sf.retrotranslator/retrotranslator-runtime/jars/retrotranslator-runtime-1.2.7.jar
./cache/velocity/velocity/jars/velocity-1.5.jar
./cache/commons-cli/commons-cli/jars/commons-cli-1.2.jar
./cache/commons-cli/commons-cli/javadocs/commons-cli-1.2-javadoc.jar
./cache/commons-cli/commons-cli/sources/commons-cli-1.2-sources.jar
./cache/org.javassist/javassist/bundles/javassist-3.20.0-GA.jar
./cache/portlet-api/portlet-api/jars/portlet-api-1.0.jar
./cache/woodstox/wstx-asl/jars/wstx-asl-3.2.7.jar
./cache/org.apache.ant/ant/jars/ant-1.7.0.jar
./cache/org.apache.ant/ant-launcher/jars/ant-launcher-1.7.0.jar
./cache/commons-httpclient/commons-httpclient/jars/commons-httpclient-3.1.jar
./cache/com.caucho/hessian/jars/hessian-4.0.7.jar
./cache/com.caucho/hessian/jars/hessian-3.0.20.jar
./cache/org.apache.commons/commons-lang3/jars/commons-lang3-3.4.jar
./cache/junit/junit/jars/junit-4.8.1.jar
./cache/junit/junit/sources/junit-4.8.1-sources.jar
./cache/org.apache.geronimo.specs/geronimo-jta_1.1_spec/jars/geronimo-jta_1.1_spec-1.1.1.jar
./cache/org.apache.geronimo.specs/geronimo-jms_1.1_spec/jars/geronimo-jms_1.1_spec-1.0.jar
./cache/org.apache.geronimo.specs/geronimo-stax-api_1.0_spec/bundles/geronimo-stax-api_1.0_spec-1.0.1.jar
./cache/xml-resolver/xml-resolver/jars/xml-resolver-1.2.jar
./cache/org.eclipse.persistence/javax.persistence/jars/javax.persistence-2.0.5.jar
./cache/commons-dbcp/commons-dbcp/jars/commons-dbcp-1.4.jar
./cache/commons-dbcp/commons-dbcp/javadocs/commons-dbcp-1.4-javadoc.jar
./cache/commons-dbcp/commons-dbcp/sources/commons-dbcp-1.4-sources.jar
./cache/org.apache.taglibs/taglibs-standard-spec/bundles/taglibs-standard-spec-1.2.5.jar
./cache/org.apache.taglibs/taglibs-standard-impl/bundles/taglibs-standard-impl-1.2.5.jar
./cache/commons-fileupload/commons-fileupload/jars/commons-fileupload-1.3.1.jar
./cache/org.apache.aries.blueprint/blueprint-parser/jars/blueprint-parser-1.3.1.jar
./cache/org.apache.aries.blueprint/org.apache.aries.blueprint.core/bundles/org.apache.aries.blueprint.core-1.0.0.jar
./cache/org.apache.aries.blueprint/org.apache.aries.blueprint.api/bundles/org.apache.aries.blueprint.api-1.0.0.jar
./cache/org.springframework.security/spring-security-web/jars/spring-security-web-4.0.3.RELEASE.jar
./cache/org.springframework.security/spring-security-core/jars/spring-security-core-4.0.3.RELEASE.jar
./cache/org.springframework.security/spring-security-openid/jars/spring-security-openid-4.0.3.RELEASE.jar
./cache/org.springframework.security/spring-security-taglibs/jars/spring-security-taglibs-4.0.3.RELEASE.jar
./cache/org.springframework.security/spring-security-config/jars/spring-security-config-4.0.3.RELEASE.jar
./cache/org.springframework.security/spring-security-acl/jars/spring-security-acl-4.0.3.RELEASE.jar
./cache/javax.validation/validation-api/jars/validation-api-1.1.0.Final.jar
./cache/commons-pool/commons-pool/jars/commons-pool-1.5.4.jar
./cache/commons-pool/commons-pool/javadocs/commons-pool-1.5.4-javadoc.jar
./cache/commons-pool/commons-pool/sources/commons-pool-1.5.4-sources.jar
./cache/net.jcip/jcip-annotations/jars/jcip-annotations-1.0.jar
./cache/aopalliance/aopalliance/jars/aopalliance-1.0.jar
./cache/org.esgf/esgf-security/jars/esgf-security-2.7.6.jar
./cache/org.esgf/esgf-security/jars/esgf-security-2.7.5.jar
./cache/org.esgf/esgf-security/jars/esgf-security-test-2.7.5.jar
./cache/org.esgf/esgf-security/jars/esgf-security-test-2.7.6.jar
./cache/org.esgf/esgf-node-manager/jars/esgf-node-manager-connector-0.7.15.jar
./cache/org.esgf/esgf-node-manager/jars/esgf-node-manager-filters-0.7.16.jar
./cache/org.esgf/esgf-node-manager/jars/esgf-node-manager-accesslog-client-0.7.16.jar
./cache/org.esgf/esgf-node-manager/jars/esgf-node-manager-accesslog-client-0.7.15.jar
./cache/org.esgf/esgf-node-manager/jars/esgf-node-manager-common-0.7.15.jar
./cache/org.esgf/esgf-node-manager/jars/esgf-node-manager-common-0.7.16.jar
./cache/org.esgf/esgf-node-manager/jars/esgf-node-manager-connector-0.7.16.jar
./cache/org.esgf/esgf-node-manager/jars/esgf-node-manager-filters-0.7.15.jar
./cache/org.esgf/esg-orp/jars/esg-orp-2.8.8.jar
./cache/org.esgf/esg-orp/jars/esg-orp-test-2.8.10.jar
./cache/org.esgf/esg-orp/jars/esg-orp-test-2.8.8.jar
./cache/org.esgf/esg-orp/jars/esg-orp-2.8.7.jar
./cache/org.esgf/esg-orp/jars/esg-orp-2.8.10.jar
./cache/org.esgf/esg-orp/jars/esg-orp-test-2.8.7.jar
./cache/xml-apis/xml-apis/jars/xml-apis-1.3.04.jar
./cache/xml-apis/xml-apis/jars/xml-apis-1.4.01.jar
./cache/org.apache.tiles/tiles-template/jars/tiles-template-2.2.2.jar
./cache/org.apache.tiles/tiles-servlet/jars/tiles-servlet-2.2.2.jar
./cache/org.apache.tiles/tiles-jsp/jars/tiles-jsp-2.1.4.jar
./cache/org.apache.tiles/tiles-jsp/jars/tiles-jsp-2.2.2.jar
./cache/org.apache.tiles/tiles-core/jars/tiles-core-2.1.4.jar
./cache/org.apache.tiles/tiles-core/jars/tiles-core-2.2.2.jar
./cache/org.apache.tiles/tiles-api/jars/tiles-api-2.1.4.jar
./cache/org.apache.tiles/tiles-api/jars/tiles-api-2.2.2.jar
./cache/org.apache.tiles/tiles-compat/jars/tiles-compat-2.2.2.jar
./cache/org.postgresql/postgresql/bundles/postgresql-9.4.1208.jre7.jar
./cache/xml-security/xmlsec/jars/xmlsec-1.4.2.jar
./cache/javax.ws.rs/javax.ws.rs-api/jars/javax.ws.rs-api-2.0.1.jar
./cache/xom/xom/jars/xom-1.0.jar
./cache/dom4j/dom4j/jars/dom4j-1.6.1.jar
./cache/com.rometools/rome/jars/rome-1.5.0.jar
./cache/com.rometools/rome-utils/jars/rome-utils-1.5.0.jar
./cache/jaxen/jaxen/jars/jaxen-1.1.3.jar
./cache/javax.servlet.jsp/jsp-api/jars/jsp-api-2.1.jar
./cache/unidata.thredds/netcdf/jars/netcdf-4.0.jar
./cache/logkit/logkit/jars/logkit-1.0.1.jar
./cache/com.google.inject/guice/jars/guice-2.0.jar
./cache/org.apache.lucene/lucene-queries/jars/lucene-queries-2.9.1.jar
./cache/org.apache.lucene/lucene-memory/jars/lucene-memory-2.9.1.jar
./cache/org.apache.lucene/lucene-analyzers/jars/lucene-analyzers-2.9.1.jar
./cache/org.apache.lucene/lucene-highlighter/jars/lucene-highlighter-2.9.1.jar
./cache/org.apache.lucene/lucene-spellchecker/jars/lucene-spellchecker-2.9.1.jar
./cache/org.apache.lucene/lucene-snowball/jars/lucene-snowball-2.9.1.jar
./cache/org.apache.lucene/lucene-misc/jars/lucene-misc-2.9.1.jar
./cache/org.apache.lucene/lucene-core/jars/lucene-core-2.9.1.jar
./cache/asm/asm-tree/jars/asm-tree-3.0.jar
./cache/asm/asm/jars/asm-3.0.jar
./cache/commons-collections/commons-collections/jars/commons-collections-3.2.1.jar
./cache/com.sun.xml.bind/jaxb-api/jars/jaxb-api-2.2.jar
./cache/com.sun.xml.bind/jaxb-impl/jars/jaxb-impl-2.2.jar
./cache/com.sun.xml.bind/jaxb-xjc/jars/jaxb-xjc-2.2.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-security/2.4.0/esgf-security-2.4.0.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-security/2.4.0/esgf-security-test-2.4.0.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-security/2.5.10/esgf-security.2.5.10.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-security/2.5.10/esgf-security-test.2.5.10.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-security/2.7.0/esgf-security.2.7.0.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-security/2.7.0/esgf-security-test.2.7.0.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-security/2.6.0/esgf-security.2.6.0.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-security/2.6.0/esgf-security-test.2.6.0.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-security/2.5.2/esgf-security-test.2.5.2.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-security/2.5.2/esgf-security.2.5.2.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-security/2.7.6/esgf-security.2.7.6.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-security/2.7.6/esgf-security-test.2.7.6.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-security/2.7.5/esgf-security.2.7.5.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-security/2.7.5/esgf-security-test.2.7.5.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-security/2.7.4/esgf-security-test.2.7.4.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-security/2.7.4/esgf-security.2.7.4.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-security/2.7.1/esgf-security.2.7.1.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-security/2.7.1/esgf-security-test.2.7.1.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-security/2.5.1/esgf-security.2.5.1.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-security/2.5.1/esgf-security-test.2.5.1.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-security/2.5.0/esgf-security-test.2.5.0.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-security/2.5.0/esgf-security.2.5.0.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-node-manager/0.7.9/esgf-node-manager-filters.0.7.9.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-node-manager/0.7.9/esgf-node-manager-connector.0.7.9.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-node-manager/0.7.9/esgf-node-manager-common.0.7.9.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-node-manager/0.7.9/esgf-node-manager-accesslog-client.0.7.9.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-node-manager/0.7.15/esgf-node-manager-common.0.7.15.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-node-manager/0.7.15/esgf-node-manager-filters.0.7.15.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-node-manager/0.7.15/esgf-node-manager-connector.0.7.15.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-node-manager/0.7.15/esgf-node-manager-accesslog-client.0.7.15.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-node-manager/0.7.16/esgf-node-manager-common.0.7.16.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-node-manager/0.7.16/esgf-node-manager-filters.0.7.16.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-node-manager/0.7.16/esgf-node-manager-accesslog-client.0.7.16.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-node-manager/0.7.16/esgf-node-manager-connector.0.7.16.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-node-manager/0.7.0/esgf-node-manager-filters.0.7.0.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-node-manager/0.7.0/esgf-node-manager-accesslog-client.0.7.0.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-node-manager/0.7.0/esgf-node-manager-connector.0.7.0.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-node-manager/0.7.0/esgf-node-manager-common.0.7.0.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-node-manager/0.7.1/esgf-node-manager-filters.0.7.1.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-node-manager/0.7.1/esgf-node-manager-accesslog-client.0.7.1.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-node-manager/0.7.1/esgf-node-manager-connector.0.7.1.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-node-manager/0.7.1/esgf-node-manager-common.0.7.1.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-node-manager/0.7.13/esgf-node-manager-filters.0.7.13.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-node-manager/0.7.13/esgf-node-manager-common.0.7.13.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-node-manager/0.7.13/esgf-node-manager-connector.0.7.13.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-node-manager/0.7.13/esgf-node-manager-accesslog-client.0.7.13.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-idp/2.6.0/esgf-idp.2.6.0.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-idp/2.6.0/esgf-idp-test.2.6.0.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-idp/2.7.2/esgf-idp.2.7.2.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-idp/2.7.2/esgf-idp-test.2.7.2.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-idp/2.6.2/esgf-idp.2.6.2.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-idp/2.6.2/esgf-idp-test.2.6.2.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-idp/2.7.1/esgf-idp-test.2.7.1.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-idp/2.7.1/esgf-idp.2.7.1.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-idp/2.4.12/esgf-idp-test.2.4.12.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-idp/2.4.12/esgf-idp.2.4.12.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-idp/2.6.1/esgf-idp.2.6.1.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-idp/2.6.1/esgf-idp-test.2.6.1.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-idp/2.5.0/esgf-idp.2.5.0.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-idp/2.5.0/esgf-idp-test.2.5.0.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.8.7/esg-orp.2.8.7.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.8.7/esg-orp-test.2.8.7.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.3.0/esg-orp-2.3.0.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.3.0/esg-orp-test-2.3.0.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.7.0/esg-orp.2.7.0.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.7.0/esg-orp-test.2.7.0.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.3.1/esg-orp-2.3.1.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.3.1/esg-orp-test-2.3.1.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.3.4/esg-orp-2.3.4.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.3.4/esg-orp-test-2.3.4.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.3.3/esg-orp-test-2.3.3.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.3.3/esg-orp-2.3.3.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.8.0/esg-orp-test.2.8.0.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.8.0/esg-orp.2.8.0.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.3.5/esg-orp-test-2.3.5.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.3.5/esg-orp-2.3.5.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.8.1/esg-orp.2.8.1.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.8.1/esg-orp-test.2.8.1.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.3.2/esg-orp-test-2.3.2.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.3.2/esg-orp-2.3.2.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.8.2/esg-orp-test.2.8.2.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.8.2/esg-orp.2.8.2.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.8.8/esg-orp-test.2.8.8.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.8.8/esg-orp.2.8.8.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.8.10/esg-orp.2.8.10.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.8.10/esg-orp-test.2.8.10.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.3.6/esg-orp-test-2.3.6.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.3.6/esg-orp-2.3.6.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.4.10/esg-orp.2.4.10.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.4.10/esg-orp-test.2.4.10.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.8.4/esg-orp-test.2.8.4.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.8.4/esg-orp.2.8.4.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.4.2/esg-orp.2.4.2.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.4.2/esg-orp-test.2.4.2.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.3.9/esg-orp-test.2.3.9.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-orp/2.3.9/esg-orp.2.3.9.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-search/4.8.0/esg-search.4.8.0.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-search/4.8.4/esg-search.4.8.4.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-search/4.8.1/esg-search.4.8.1.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-search/4.5.0/esg-search.4.5.0.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-search/4.6.0/esg-search.4.6.0.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-search/3.9.4/esg-search.3.9.4.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esg-search/4.8.2/esg-search.4.8.2.jar
./local/esgf-artifacts/repositories/esgf-repo-devel/org.esgf/esgf-desktop/0.0.20/esgf-desktop.0.0.20.jar
./local/esgf-artifacts/repositories/esgf-repo-share/xalan/serializer/2.9.1/serializer-2.9.1.jar
./local/esgf-artifacts/repositories/esgf-repo-share/postgresql/postgresql/8.4-703.jdbc3/postgresql-8.4-703.jdbc3.jar
./local/esgf-artifacts/repositories/esgf-repo-share/javax.mail.mail/1.4.3/mail-1.4.3.jar
./local/esgf-artifacts/repositories/esgf-repo-share/org.openid4java/openid4java/0.9.6/openid4java-0.9.6.jar
./local/esgf-artifacts/repositories/esgf-repo-share/jce-jdk13/jce-jdk13/1.3.1/jce-jdk13-1.3.1.jar
./local/esgf-artifacts/repositories/esgf-repo-share/eske/eske-utils-xml/1.0.0/eske-utils-xml-1.0.0.jar
./local/esgf-artifacts/repositories/esgf-repo-share/ognl/ognl/2.7.3/ognl-2.7.3.jar
./local/esgf-artifacts/repositories/esgf-repo-share/edu.ucar.unidata/tds/4.1/tds-4.1.jar
./local/esgf-artifacts/repositories/esgf-repo-share/org.opensaml/xmltooling/1.2.2/xmltooling-1.2.2.jar
./local/esgf-artifacts/repositories/esgf-repo-share/org.opensaml/opensaml/2.3.2/opensaml-2.3.2.jar
./local/esgf-artifacts/repositories/esgf-repo-share/org.opensaml/openws/1.3.1/openws-1.3.1.jar
./local/esgf-artifacts/repositories/esgf-repo-share/org.opensaml/XSGroupRole/1.0.0/XSGroupRole-1.0.0.jar
./local/esgf-artifacts/repositories/esgf-repo-share/org.globusonline/java_nexus_client/0.0.2-SNAPSHOT/java_nexus_client-0.0.2-SNAPSHOT.jar
./local/esgf-artifacts/repositories/esgf-repo-share/org.globusonline/JGOClient/1.0.4/JGOClient-1.0.4.jar
./local/esgf-artifacts/repositories/esgf-repo-share/org.globusonline/JGOClient/1.0.2/JGOClient-1.0.2.jar
./local/esgf-artifacts/repositories/esgf-repo-share/org.globusonline/JGOClient/1.0.1/JGOClient-1.0.1.jar
./local/esgf-artifacts/repositories/esgf-repo-share/org.globusonline/JGOClient/1.0.3/JGOClient-1.0.3.jar
./local/esgf-artifacts/repositories/esgf-repo-share/velocity/velocity/1.5/velocity-1.5.jar
./local/esgf-artifacts/repositories/esgf-repo-share/com.caucho/hessian/3.0.20/hessian-3.0.20.jar
./local/esgf-artifacts/repositories/esgf-repo-share/com.caucho/hessian/4.0.7/hessian-4.0.7.jar
./local/esgf-artifacts/repositories/esgf-repo-share/com.springsource.com.caucho/com.springsource.com.caucho/3.2.1/com.springsource.com.caucho-3.2.1.jar
./local/esgf-artifacts/repositories/esgf-repo-share/claymoresystems/puretls/1.0/puretls-1.0.jar
./local/esgf-artifacts/repositories/esgf-repo-share/xml-security/xmlsec/1.4.2/xmlsec-1.4.2.jar
./local/esgf-artifacts/repositories/esgf-repo-share/globus/cog-jglobus/1.8.0/cog-jglobus-1.8.0.jar
./local/esgf-artifacts/repositories/esgf-repo-share/globus/JGOClient/1.0/JGOClient-1.0.jar
./local/esgf-artifacts/repositories/esgf-repo-share/globus/JGOClient/1.0.2/JGOClient-1.0.2.jar
./local/esgf-artifacts/repositories/esgf-repo-share/unidata.thredds/netcdf/4.0/netcdf-4.0.jar
./local/esgf-artifacts/repositories/esgf-repo-share/unidata.thredds/netcdfAll/4.6.5/netcdfAll-4.6.5.jar
./local/esgf-artifacts/repositories/esgf-repo-share/cryptix/cryptix-asn1/1.0/cryptix-asn1-1.0.jar
./local/esgf-artifacts/repositories/esgf-repo-share/cryptix/cryptix-base/1.0/cryptix-base-1.0.jar
./local/esgf-artifacts/repositories/esgf-repo-share/cryptix/cryptix/3.2/cryptix-3.2.jar
./local/esgf-artifacts/repositories/esgf-repo-share/com.sun.xml.bind/jaxb-api/2.2/jaxb-api-2.2.jar
./local/esgf-artifacts/repositories/esgf-repo-share/com.sun.xml.bind/jaxb-impl/2.2/jaxb-impl-2.2.jar
./local/esgf-artifacts/repositories/esgf-repo-share/com.sun.xml.bind/jaxb-xjc/2.2/jaxb-xjc-2.2.jar
./local/esgf-artifacts/repositories/esgf-repo-share/com.sun.xml.bind/jaxb-xjc/2.2/jaxb-xjc-2.2-sources.jar
./local/esgf-artifacts/repositories/esgf-repo/org/esgf/esg-myproxy-logon/0.9.0/esg-myproxy-logon-0.9.0.jar
Python packages installed with CoG
bleach==1.4.2
Django==1.9.4
django-contrib-comments==1.6.2
django-grappelli==2.8.1
django-openid-auth==0.7
django-simple-captcha==0.5.1
globusonline-transfer-api-client==0.10.16
html5lib==1.0b8
httplib2==0.9.2
oauth2client==2.0.1
passlib==1.6.5
Pillow==3.1.0
psycopg2==2.5.2
pyasn1==0.1.9
pyasn1-modules==0.0.8
pysqlite==2.8.1
python-openid==2.2.5
rsa==3.4.2
six==1.10.0
South==1.0.2
SQLAlchemy==1.0.11
Python packages installed with UV-CDAT
AutoAPI-1.0-py2.7.egg-info
cdat_info-0.0-py2.7.egg-info
cdms-1.0-py2.7.egg-info
cdms2-5.0-py2.7.egg-info
cdtime-3.2-py2.7.egg-info
decorator-3.4.0-py2.7.egg-info
distarray-1.0-py2.7.egg-info
drslib-0.3.1p3-py2.7.egg-info
esg-1.0-py2.7.egg-info
esgcet-2.15.1-py2.7.egg
esgf_dashboard-0.0.1-py2.7.egg
esgf_node_manager-0.1.5-py2.7.egg
esgf_security-0.1.5-py2.7.egg
ipython-2.4.1-py2.7.egg-info
kinds-1.1-py2.7.egg-info
libcf-1.0_beta11-py2.7.egg-info
lxml-3.3.5-py2.7.egg-info
MA-1.0-py2.7.egg-info
metaconfig-0.1.4-py2.7.egg-info
metrics-0.1.0-py2.7.egg-info
MV-1.0-py2.7.egg-info
MV2-1.0-py2.7.egg-info
MyProxyClient-1.3.0-py2.7.egg
ncml-1.0-py2.7.egg-info
numpy-1.9.0-py2.7.egg-info
pip-1.2.1-py2.7.egg
PropertiedClasses-2.2-py2.7.egg-info
psycopg2-2.5-py2.7.egg-info
pyOpenSSL-0.13-py2.7.egg-info
pysolr-3.3.0-py2.7.egg-info
regrid-1.0-py2.7.egg-info
regrid2-3.3-py2.7.egg-info
requests-2.10.0-py2.7.egg-info
setuptools-1.4-py2.7.egg
setuptools-22.0.5-py2.7.egg
six-1.9.0-py2.7.egg
SQLAlchemy-0.7.10-py2.7.egg-info
sqlalchemy_migrate-0.6-py2.7.egg-info
Tempita-0.5.1-py2.7.egg-info
xlrd-1.0.0-py2.7.egg-info
Tomcat webapps libraries (and downloaded dependencies)
./esgf-dashboard/lib/ivy-2.3.0.jar
./esgf-desktop/dist/esgf-desktop-0.0.20.jar
./esgf-desktop/lib/fetched/activation-1.1.jar
./esgf-desktop/lib/fetched/ant-1.7.0.jar
./esgf-desktop/lib/fetched/ant-launcher-1.7.0.jar
./esgf-desktop/lib/fetched/aopalliance-1.0.jar
./esgf-desktop/lib/fetched/asm-3.0.jar
./esgf-desktop/lib/fetched/asm-tree-3.0.jar
./esgf-desktop/lib/fetched/avalon-framework-4.1.5.jar
./esgf-desktop/lib/fetched/backport-util-concurrent-3.1.jar
./esgf-desktop/lib/fetched/cobertura-1.9.4.jar
./esgf-desktop/lib/fetched/commons-beanutils-1.9.2.jar
./esgf-desktop/lib/fetched/commons-codec-1.9.jar
./esgf-desktop/lib/fetched/commons-collections-3.2.1.jar
./esgf-desktop/lib/fetched/commons-digester-2.0.jar
./esgf-desktop/lib/fetched/commons-fileupload-1.3.1.jar
./esgf-desktop/lib/fetched/commons-httpclient-3.1.jar
./esgf-desktop/lib/fetched/commons-io-2.5.jar
./esgf-desktop/lib/fetched/commons-lang-2.5.jar
./esgf-desktop/lib/fetched/commons-lang3-3.4.jar
./esgf-desktop/lib/fetched/commons-logging-1.2.jar
./esgf-desktop/lib/fetched/el-api-1.0.jar
./esgf-desktop/lib/fetched/esgf-node-manager-accesslog-client-0.7.16.jar
./esgf-desktop/lib/fetched/esgf-node-manager-common-0.7.16.jar
./esgf-desktop/lib/fetched/esgf-node-manager-connector-0.7.16.jar
./esgf-desktop/lib/fetched/esgf-node-manager-filters-0.7.16.jar
./esgf-desktop/lib/fetched/esgf-security-2.7.6.jar
./esgf-desktop/lib/fetched/esgf-security-test-2.7.6.jar
./esgf-desktop/lib/fetched/esg-orp-2.8.10.jar
./esgf-desktop/lib/fetched/esg-orp-test-2.8.10.jar
./esgf-desktop/lib/fetched/freemarker-2.3.23.jar
./esgf-desktop/lib/fetched/geronimo-jms_1.1_spec-1.0.jar
./esgf-desktop/lib/fetched/guice-2.0.jar
./esgf-desktop/lib/fetched/hessian-3.0.20.jar
./esgf-desktop/lib/fetched/httpclient-4.5.1.jar
./esgf-desktop/lib/fetched/httpcore-4.4.3.jar
./esgf-desktop/lib/fetched/javaee-api-5.0-2.jar
./esgf-desktop/lib/fetched/javassist-3.20.0-GA.jar
./esgf-desktop/lib/fetched/javax.servlet-api-3.1.0.jar
./esgf-desktop/lib/fetched/jaxb-xjc-2.2.jar
./esgf-desktop/lib/fetched/jaxen-core-1.0-FCS.jar
./esgf-desktop/lib/fetched/jaxen-jdom-1.0-FCS.jar
./esgf-desktop/lib/fetched/jcip-annotations-1.0.jar
./esgf-desktop/lib/fetched/jcl-over-slf4j-1.6.4.jar
./esgf-desktop/lib/fetched/jdom-1.1.jar
./esgf-desktop/lib/fetched/joda-convert-1.1.jar
./esgf-desktop/lib/fetched/joda-time-2.0.jar
./esgf-desktop/lib/fetched/jsp-api-2.1.jar
./esgf-desktop/lib/fetched/junit-4.8.1.jar
./esgf-desktop/lib/fetched/log4j-1.2.17.jar
./esgf-desktop/lib/fetched/logkit-1.0.1.jar
./esgf-desktop/lib/fetched/mail-1.4.3.jar
./esgf-desktop/lib/fetched/nekohtml-1.9.20.jar
./esgf-desktop/lib/fetched/ognl-3.1.4.jar
./esgf-desktop/lib/fetched/openid4java-0.9.6.jar
./esgf-desktop/lib/fetched/openid4java-nodeps-0.9.6.jar
./esgf-desktop/lib/fetched/opensaml-2.3.2.jar
./esgf-desktop/lib/fetched/openws-1.3.1.jar
./esgf-desktop/lib/fetched/oro-2.0.8.jar
./esgf-desktop/lib/fetched/postgresql-9.4.1208.jre7.jar
./esgf-desktop/lib/fetched/retrotranslator-runtime-1.2.7.jar
./esgf-desktop/lib/fetched/saxpath-1.0-FCS.jar
./esgf-desktop/lib/fetched/serializer-2.9.1.jar
./esgf-desktop/lib/fetched/servlet-api-2.5.jar
./esgf-desktop/lib/fetched/slf4j-api-1.6.4.jar
./esgf-desktop/lib/fetched/slf4j-log4j12-1.6.4.jar
./esgf-desktop/lib/fetched/spring-aop-4.2.3.RELEASE.jar
./esgf-desktop/lib/fetched/spring-beans-4.2.3.RELEASE.jar
./esgf-desktop/lib/fetched/spring-context-4.2.3.RELEASE.jar
./esgf-desktop/lib/fetched/spring-context-support-4.2.3.RELEASE.jar
./esgf-desktop/lib/fetched/spring-core-4.2.3.RELEASE.jar
./esgf-desktop/lib/fetched/spring-expression-4.2.3.RELEASE.jar
./esgf-desktop/lib/fetched/spring-jdbc-4.2.2.RELEASE.jar
./esgf-desktop/lib/fetched/spring-security-acl-4.0.3.RELEASE.jar
./esgf-desktop/lib/fetched/spring-security-config-4.0.3.RELEASE.jar
./esgf-desktop/lib/fetched/spring-security-core-4.0.3.RELEASE.jar
./esgf-desktop/lib/fetched/spring-security-openid-4.0.3.RELEASE.jar
./esgf-desktop/lib/fetched/spring-security-taglibs-4.0.3.RELEASE.jar
./esgf-desktop/lib/fetched/spring-security-web-4.0.3.RELEASE.jar
./esgf-desktop/lib/fetched/spring-tx-4.2.3.RELEASE.jar
./esgf-desktop/lib/fetched/spring-web-4.2.3.RELEASE.jar
./esgf-desktop/lib/fetched/spring-webmvc-4.2.3.RELEASE.jar
./esgf-desktop/lib/fetched/struts2-core-2.3.28.1.jar
./esgf-desktop/lib/fetched/struts2-json-plugin-2.3.28.1.jar
./esgf-desktop/lib/fetched/taglibs-standard-impl-1.2.5.jar
./esgf-desktop/lib/fetched/taglibs-standard-spec-1.2.5.jar
./esgf-desktop/lib/fetched/tds-4.1.jar
./esgf-desktop/lib/fetched/tiles-api-2.2.2.jar
./esgf-desktop/lib/fetched/tiles-compat-2.2.2.jar
./esgf-desktop/lib/fetched/tiles-core-2.2.2.jar
./esgf-desktop/lib/fetched/tiles-jsp-2.2.2.jar
./esgf-desktop/lib/fetched/tiles-servlet-2.2.2.jar
./esgf-desktop/lib/fetched/tiles-template-2.2.2.jar
./esgf-desktop/lib/fetched/velocity-1.5.jar
./esgf-desktop/lib/fetched/xalan-2.7.2.jar
./esgf-desktop/lib/fetched/xercesImpl-2.10.0.jar
./esgf-desktop/lib/fetched/xml-apis-1.4.01.jar
./esgf-desktop/lib/fetched/xmlParserAPIs-2.6.1.jar
./esgf-desktop/lib/fetched/xml-resolver-1.2.jar
./esgf-desktop/lib/fetched/xmlsec-1.4.2.jar
./esgf-desktop/lib/fetched/xmltooling-1.2.2.jar
./esgf-desktop/lib/fetched/XSGroupRole-1.0.0.jar
./esgf-desktop/lib/fetched/xwork-core-2.3.28.1.jar
./esgf-desktop/lib/ivy-2.3.0.jar
./esgf-getcert/dist/getcert.jar
./esgf-getcert/getcert.jar
./esgf-getcert/lib/bcprov-jdk16-1.45.jar
./esgf-getcert/lib/commons-logging-1.1.jar
./esgf-idp/dist/esgf-idp-2.7.2.jar
./esgf-idp/dist/esgf-idp-test-2.7.2.jar
./esgf-idp/lib/fetched/activation-1.1.jar
./esgf-idp/lib/fetched/ant-1.7.0.jar
./esgf-idp/lib/fetched/ant-launcher-1.7.0.jar
./esgf-idp/lib/fetched/aopalliance-1.0.jar
./esgf-idp/lib/fetched/asm-3.0.jar
./esgf-idp/lib/fetched/asm-tree-3.0.jar
./esgf-idp/lib/fetched/avalon-framework-4.1.5.jar
./esgf-idp/lib/fetched/backport-util-concurrent-3.1.jar
./esgf-idp/lib/fetched/cobertura-1.9.4.jar
./esgf-idp/lib/fetched/commons-beanutils-1.9.2.jar
./esgf-idp/lib/fetched/commons-cli-1.2.jar
./esgf-idp/lib/fetched/commons-codec-1.9.jar
./esgf-idp/lib/fetched/commons-collections-3.2.1.jar
./esgf-idp/lib/fetched/commons-dbcp-1.4.jar
./esgf-idp/lib/fetched/commons-dbutils-1.3.jar
./esgf-idp/lib/fetched/commons-digester-2.0.jar
./esgf-idp/lib/fetched/commons-httpclient-3.1.jar
./esgf-idp/lib/fetched/commons-io-2.4.jar
./esgf-idp/lib/fetched/commons-lang-2.5.jar
./esgf-idp/lib/fetched/commons-logging-1.2.jar
./esgf-idp/lib/fetched/commons-pool-1.5.4.jar
./esgf-idp/lib/fetched/el-api-1.0.jar
./esgf-idp/lib/fetched/esgf-node-manager-accesslog-client-0.7.16.jar
./esgf-idp/lib/fetched/esgf-node-manager-common-0.7.16.jar
./esgf-idp/lib/fetched/esgf-node-manager-connector-0.7.16.jar
./esgf-idp/lib/fetched/esgf-node-manager-filters-0.7.16.jar
./esgf-idp/lib/fetched/esgf-security-2.7.6.jar
./esgf-idp/lib/fetched/esgf-security-test-2.7.6.jar
./esgf-idp/lib/fetched/geronimo-jms_1.1_spec-1.0.jar
./esgf-idp/lib/fetched/geronimo-jta_1.1_spec-1.1.1.jar
./esgf-idp/lib/fetched/guice-2.0.jar
./esgf-idp/lib/fetched/hessian-3.0.20.jar
./esgf-idp/lib/fetched/httpclient-4.5.1.jar
./esgf-idp/lib/fetched/httpcore-4.4.3.jar
./esgf-idp/lib/fetched/javaee-api-5.0-2.jar
./esgf-idp/lib/fetched/javax.servlet-api-3.0.1.jar
./esgf-idp/lib/fetched/jaxb-api-2.2.jar
./esgf-idp/lib/fetched/jaxb-impl-2.2.jar
./esgf-idp/lib/fetched/jaxb-xjc-2.2.jar
./esgf-idp/lib/fetched/jaxen-core-1.0-FCS.jar
./esgf-idp/lib/fetched/jaxen-jdom-1.0-FCS.jar
./esgf-idp/lib/fetched/jcl-over-slf4j-1.6.4.jar
./esgf-idp/lib/fetched/jdom-1.1.jar
./esgf-idp/lib/fetched/jline-0.9.94.jar
./esgf-idp/lib/fetched/joda-convert-1.1.jar
./esgf-idp/lib/fetched/joda-time-2.0.jar
./esgf-idp/lib/fetched/jsp-api-2.1.jar
./esgf-idp/lib/fetched/junit-4.8.1.jar
./esgf-idp/lib/fetched/log4j-1.2.17.jar
./esgf-idp/lib/fetched/logkit-1.0.1.jar
./esgf-idp/lib/fetched/mail-1.4.4.jar
./esgf-idp/lib/fetched/nekohtml-1.9.20.jar
./esgf-idp/lib/fetched/openid4java-0.9.6.jar
./esgf-idp/lib/fetched/opensaml-2.3.2.jar
./esgf-idp/lib/fetched/openws-1.3.1.jar
./esgf-idp/lib/fetched/oro-2.0.8.jar
./esgf-idp/lib/fetched/postgresql-8.4-703.jdbc3.jar
./esgf-idp/lib/fetched/retrotranslator-runtime-1.2.7.jar
./esgf-idp/lib/fetched/saxpath-1.0-FCS.jar
./esgf-idp/lib/fetched/serializer-2.9.1.jar
./esgf-idp/lib/fetched/servlet-api-2.5.jar
./esgf-idp/lib/fetched/slf4j-api-1.6.4.jar
./esgf-idp/lib/fetched/slf4j-log4j12-1.6.4.jar
./esgf-idp/lib/fetched/spring-aop-4.2.3.RELEASE.jar
./esgf-idp/lib/fetched/spring-beans-4.2.3.RELEASE.jar
./esgf-idp/lib/fetched/spring-context-4.2.3.RELEASE.jar
./esgf-idp/lib/fetched/spring-context-support-4.2.3.RELEASE.jar
./esgf-idp/lib/fetched/spring-core-4.2.3.RELEASE.jar
./esgf-idp/lib/fetched/spring-expression-4.2.3.RELEASE.jar
./esgf-idp/lib/fetched/spring-jdbc-4.2.2.RELEASE.jar
./esgf-idp/lib/fetched/spring-security-acl-4.0.3.RELEASE.jar
./esgf-idp/lib/fetched/spring-security-config-4.0.3.RELEASE.jar
./esgf-idp/lib/fetched/spring-security-core-4.0.3.RELEASE.jar
./esgf-idp/lib/fetched/spring-security-openid-4.0.3.RELEASE.jar
./esgf-idp/lib/fetched/spring-security-taglibs-4.0.3.RELEASE.jar
./esgf-idp/lib/fetched/spring-security-web-4.0.3.RELEASE.jar
./esgf-idp/lib/fetched/spring-tx-4.2.3.RELEASE.jar
./esgf-idp/lib/fetched/spring-web-4.2.3.RELEASE.jar
./esgf-idp/lib/fetched/spring-webmvc-4.2.3.RELEASE.jar
./esgf-idp/lib/fetched/taglibs-standard-impl-1.2.5.jar
./esgf-idp/lib/fetched/taglibs-standard-spec-1.2.5.jar
./esgf-idp/lib/fetched/tds-4.1.jar
./esgf-idp/lib/fetched/tiles-api-2.2.2.jar
./esgf-idp/lib/fetched/tiles-compat-2.2.2.jar
./esgf-idp/lib/fetched/tiles-core-2.2.2.jar
./esgf-idp/lib/fetched/tiles-jsp-2.2.2.jar
./esgf-idp/lib/fetched/tiles-servlet-2.2.2.jar
./esgf-idp/lib/fetched/tiles-template-2.2.2.jar
./esgf-idp/lib/fetched/velocity-1.5.jar
./esgf-idp/lib/fetched/xalan-2.7.2.jar
./esgf-idp/lib/fetched/xercesImpl-2.10.0.jar
./esgf-idp/lib/fetched/xml-apis-1.4.01.jar
./esgf-idp/lib/fetched/xmlParserAPIs-2.6.1.jar
./esgf-idp/lib/fetched/xml-resolver-1.2.jar
./esgf-idp/lib/fetched/xmlsec-1.4.2.jar
./esgf-idp/lib/fetched/xmltooling-1.2.2.jar
./esgf-idp/lib/fetched/XSGroupRole-1.0.0.jar
./esgf-idp/lib/ivy-2.3.0.jar
./esgf-node-manager/dist/esgf-node-manager-0.7.16.jar
./esgf-node-manager/dist/esgf-node-manager-accesslog-client-0.7.16.jar
./esgf-node-manager/dist/esgf-node-manager-accesslog-service-0.7.16.jar
./esgf-node-manager/dist/esgf-node-manager-common-0.7.16.jar
./esgf-node-manager/dist/esgf-node-manager-connector-0.7.16.jar
./esgf-node-manager/dist/esgf-node-manager-filters-0.7.16.jar
./esgf-node-manager/lib/fetched/activation-1.1.jar
./esgf-node-manager/lib/fetched/ant-1.7.0.jar
./esgf-node-manager/lib/fetched/ant-launcher-1.7.0.jar
./esgf-node-manager/lib/fetched/asm-3.0.jar
./esgf-node-manager/lib/fetched/asm-tree-3.0.jar
./esgf-node-manager/lib/fetched/avalon-framework-4.1.3.jar
./esgf-node-manager/lib/fetched/cobertura-1.9.4.jar
./esgf-node-manager/lib/fetched/cobertura-1.9.4-javadoc.jar
./esgf-node-manager/lib/fetched/cobertura-1.9.4-sources.jar
./esgf-node-manager/lib/fetched/commons-cli-1.2.jar
./esgf-node-manager/lib/fetched/commons-cli-1.2-javadoc.jar
./esgf-node-manager/lib/fetched/commons-cli-1.2-sources.jar
./esgf-node-manager/lib/fetched/commons-codec-1.4.jar
./esgf-node-manager/lib/fetched/commons-codec-1.4-javadoc.jar
./esgf-node-manager/lib/fetched/commons-codec-1.4-sources.jar
./esgf-node-manager/lib/fetched/commons-dbcp-1.4.jar
./esgf-node-manager/lib/fetched/commons-dbcp-1.4-javadoc.jar
./esgf-node-manager/lib/fetched/commons-dbcp-1.4-sources.jar
./esgf-node-manager/lib/fetched/commons-dbutils-1.3.jar
./esgf-node-manager/lib/fetched/commons-dbutils-1.3-javadoc.jar
./esgf-node-manager/lib/fetched/commons-dbutils-1.3-sources.jar
./esgf-node-manager/lib/fetched/commons-lang-2.5.jar
./esgf-node-manager/lib/fetched/commons-lang-2.5-javadoc.jar
./esgf-node-manager/lib/fetched/commons-lang-2.5-sources.jar
./esgf-node-manager/lib/fetched/commons-logging-1.1.1.jar
./esgf-node-manager/lib/fetched/commons-logging-1.1.1-javadoc.jar
./esgf-node-manager/lib/fetched/commons-logging-1.1.1-sources.jar
./esgf-node-manager/lib/fetched/commons-pool-1.5.4.jar
./esgf-node-manager/lib/fetched/commons-pool-1.5.4-javadoc.jar
./esgf-node-manager/lib/fetched/commons-pool-1.5.4-sources.jar
./esgf-node-manager/lib/fetched/geronimo-jta_1.1_spec-1.1.1.jar
./esgf-node-manager/lib/fetched/hessian-3.0.20.jar
./esgf-node-manager/lib/fetched/javax.servlet-api-3.0.1.jar
./esgf-node-manager/lib/fetched/javax.servlet-api-3.0.1-javadoc.jar
./esgf-node-manager/lib/fetched/javax.servlet-api-3.0.1-sources.jar
./esgf-node-manager/lib/fetched/jaxb-api-2.2.jar
./esgf-node-manager/lib/fetched/jaxb-impl-2.2.jar
./esgf-node-manager/lib/fetched/jaxb-xjc-2.2.jar
./esgf-node-manager/lib/fetched/jline-0.9.94.jar
./esgf-node-manager/lib/fetched/jline-0.9.94-sources.jar
./esgf-node-manager/lib/fetched/junit-4.8.1.jar
./esgf-node-manager/lib/fetched/junit-4.8.1-sources.jar
./esgf-node-manager/lib/fetched/log4j-1.2.14.jar
./esgf-node-manager/lib/fetched/log4j-1.2.14-sources.jar
./esgf-node-manager/lib/fetched/logkit-1.0.1.jar
./esgf-node-manager/lib/fetched/mail-1.4.4.jar
./esgf-node-manager/lib/fetched/mail-1.4.4-sources.jar
./esgf-node-manager/lib/fetched/oro-2.0.8.jar
./esgf-node-manager/lib/fetched/postgresql-8.4-703.jdbc3.jar
./esgf-node-manager/lib/fetched/servlet-api-2.3.jar
./esgf-node-manager/lib/ivy-2.3.0.jar
./esgf-security/dist/esgf-security-2.7.6.jar
./esgf-security/dist/esgf-security-test-2.7.6.jar
./esgf-security/dist/esgf-security-user-migration-2.7.6.jar
./esgf-security/lib/fetched/activation-1.1.jar
./esgf-security/lib/fetched/ant-1.7.0.jar
./esgf-security/lib/fetched/ant-launcher-1.7.0.jar
./esgf-security/lib/fetched/aopalliance-1.0.jar
./esgf-security/lib/fetched/asm-3.0.jar
./esgf-security/lib/fetched/asm-tree-3.0.jar
./esgf-security/lib/fetched/avalon-framework-4.1.5.jar
./esgf-security/lib/fetched/cobertura-1.9.4.jar
./esgf-security/lib/fetched/commons-beanutils-1.9.2.jar
./esgf-security/lib/fetched/commons-cli-1.2.jar
./esgf-security/lib/fetched/commons-codec-1.9.jar
./esgf-security/lib/fetched/commons-collections-3.2.1.jar
./esgf-security/lib/fetched/commons-dbcp-1.4.jar
./esgf-security/lib/fetched/commons-dbutils-1.3.jar
./esgf-security/lib/fetched/commons-digester-2.0.jar
./esgf-security/lib/fetched/commons-io-2.4.jar
./esgf-security/lib/fetched/commons-lang-2.5.jar
./esgf-security/lib/fetched/commons-logging-1.2.jar
./esgf-security/lib/fetched/commons-pool-1.5.4.jar
./esgf-security/lib/fetched/el-api-1.0.jar
./esgf-security/lib/fetched/esgf-node-manager-accesslog-client-0.7.16.jar
./esgf-security/lib/fetched/esgf-node-manager-common-0.7.16.jar
./esgf-security/lib/fetched/esgf-node-manager-connector-0.7.16.jar
./esgf-security/lib/fetched/esgf-node-manager-filters-0.7.16.jar
./esgf-security/lib/fetched/geronimo-jta_1.1_spec-1.1.1.jar
./esgf-security/lib/fetched/hessian-3.0.20.jar
./esgf-security/lib/fetched/httpclient-4.5.1.jar
./esgf-security/lib/fetched/httpcore-4.4.3.jar
./esgf-security/lib/fetched/javax.servlet-api-3.0.1.jar
./esgf-security/lib/fetched/jaxb-api-2.2.jar
./esgf-security/lib/fetched/jaxb-impl-2.2.jar
./esgf-security/lib/fetched/jaxb-xjc-2.2.jar
./esgf-security/lib/fetched/jdom-1.1.jar
./esgf-security/lib/fetched/jline-0.9.94.jar
./esgf-security/lib/fetched/joda-time-2.0.jar
./esgf-security/lib/fetched/jsp-api-2.1.jar
./esgf-security/lib/fetched/junit-4.8.1.jar
./esgf-security/lib/fetched/log4j-1.2.17.jar
./esgf-security/lib/fetched/logkit-1.0.1.jar
./esgf-security/lib/fetched/mail-1.4.4.jar
./esgf-security/lib/fetched/opensaml-2.3.2.jar
./esgf-security/lib/fetched/openws-1.3.1.jar
./esgf-security/lib/fetched/oro-2.0.8.jar
./esgf-security/lib/fetched/postgresql-8.4-703.jdbc3.jar
./esgf-security/lib/fetched/serializer-2.9.1.jar
./esgf-security/lib/fetched/servlet-api-2.5.jar
./esgf-security/lib/fetched/slf4j-api-1.6.1.jar
./esgf-security/lib/fetched/slf4j-log4j12-1.6.1.jar
./esgf-security/lib/fetched/spring-aop-4.2.3.RELEASE.jar
./esgf-security/lib/fetched/spring-beans-4.2.3.RELEASE.jar
./esgf-security/lib/fetched/spring-context-4.2.3.RELEASE.jar
./esgf-security/lib/fetched/spring-core-4.2.3.RELEASE.jar
./esgf-security/lib/fetched/spring-expression-4.2.3.RELEASE.jar
./esgf-security/lib/fetched/spring-web-4.2.3.RELEASE.jar
./esgf-security/lib/fetched/spring-webmvc-4.2.3.RELEASE.jar
./esgf-security/lib/fetched/taglibs-standard-impl-1.2.5.jar
./esgf-security/lib/fetched/taglibs-standard-spec-1.2.5.jar
./esgf-security/lib/fetched/tiles-api-2.1.4.jar
./esgf-security/lib/fetched/tiles-core-2.1.4.jar
./esgf-security/lib/fetched/tiles-jsp-2.1.4.jar
./esgf-security/lib/fetched/velocity-1.5.jar
./esgf-security/lib/fetched/xalan-2.7.2.jar
./esgf-security/lib/fetched/xercesImpl-2.9.1.jar
./esgf-security/lib/fetched/xml-apis-1.3.04.jar
./esgf-security/lib/fetched/xmlsec-1.4.2.jar
./esgf-security/lib/fetched/xmltooling-1.2.2.jar
./esgf-security/lib/fetched/XSGroupRole-1.0.0.jar
./esgf-security/lib/ivy-2.3.0.jar
./esg-orp/dist/esg-orp-2.8.10.jar
./esg-orp/dist/esg-orp-test-2.8.10.jar
./esg-orp/lib/fetched/activation-1.1.jar
./esg-orp/lib/fetched/ant-1.7.0.jar
./esg-orp/lib/fetched/ant-launcher-1.7.0.jar
./esg-orp/lib/fetched/aopalliance-1.0.jar
./esg-orp/lib/fetched/asm-3.0.jar
./esg-orp/lib/fetched/asm-tree-3.0.jar
./esg-orp/lib/fetched/avalon-framework-4.1.5.jar
./esg-orp/lib/fetched/backport-util-concurrent-3.1.jar
./esg-orp/lib/fetched/cobertura-1.9.4.jar
./esg-orp/lib/fetched/commons-beanutils-1.9.2.jar
./esg-orp/lib/fetched/commons-codec-1.9.jar
./esg-orp/lib/fetched/commons-collections-3.2.1.jar
./esg-orp/lib/fetched/commons-digester-2.0.jar
./esg-orp/lib/fetched/commons-httpclient-3.1.jar
./esg-orp/lib/fetched/commons-io-2.4.jar
./esg-orp/lib/fetched/commons-lang-2.5.jar
./esg-orp/lib/fetched/commons-logging-1.2.jar
./esg-orp/lib/fetched/el-api-1.0.jar
./esg-orp/lib/fetched/esgf-security-2.7.6.jar
./esg-orp/lib/fetched/esgf-security-test-2.7.6.jar
./esg-orp/lib/fetched/geronimo-jms_1.1_spec-1.0.jar
./esg-orp/lib/fetched/guice-2.0.jar
./esg-orp/lib/fetched/hessian-3.0.20.jar
./esg-orp/lib/fetched/httpclient-4.5.1.jar
./esg-orp/lib/fetched/httpcore-4.4.3.jar
./esg-orp/lib/fetched/javaee-api-5.0-2.jar
./esg-orp/lib/fetched/javax.servlet-api-3.0.1.jar
./esg-orp/lib/fetched/jaxb-xjc-2.2.jar
./esg-orp/lib/fetched/jaxen-core-1.0-FCS.jar
./esg-orp/lib/fetched/jaxen-jdom-1.0-FCS.jar
./esg-orp/lib/fetched/jcip-annotations-1.0.jar
./esg-orp/lib/fetched/jcl-over-slf4j-1.6.4.jar
./esg-orp/lib/fetched/jdom-1.1.jar
./esg-orp/lib/fetched/joda-convert-1.1.jar
./esg-orp/lib/fetched/joda-time-2.0.jar
./esg-orp/lib/fetched/jsp-api-2.1.jar
./esg-orp/lib/fetched/junit-4.8.1.jar
./esg-orp/lib/fetched/log4j-1.2.17.jar
./esg-orp/lib/fetched/logkit-1.0.1.jar
./esg-orp/lib/fetched/mail-1.4.3.jar
./esg-orp/lib/fetched/nekohtml-1.9.20.jar
./esg-orp/lib/fetched/openid4java-0.9.6.jar
./esg-orp/lib/fetched/openid4java-nodeps-0.9.6.jar
./esg-orp/lib/fetched/opensaml-2.3.2.jar
./esg-orp/lib/fetched/openws-1.3.1.jar
./esg-orp/lib/fetched/oro-2.0.8.jar
./esg-orp/lib/fetched/retrotranslator-runtime-1.2.7.jar
./esg-orp/lib/fetched/saxpath-1.0-FCS.jar
./esg-orp/lib/fetched/serializer-2.9.1.jar
./esg-orp/lib/fetched/servlet-api-2.5.jar
./esg-orp/lib/fetched/slf4j-api-1.6.4.jar
./esg-orp/lib/fetched/slf4j-log4j12-1.6.4.jar
./esg-orp/lib/fetched/spring-aop-4.2.3.RELEASE.jar
./esg-orp/lib/fetched/spring-beans-4.2.3.RELEASE.jar
./esg-orp/lib/fetched/spring-context-4.2.3.RELEASE.jar
./esg-orp/lib/fetched/spring-context-support-4.2.3.RELEASE.jar
./esg-orp/lib/fetched/spring-core-4.2.3.RELEASE.jar
./esg-orp/lib/fetched/spring-expression-4.2.3.RELEASE.jar
./esg-orp/lib/fetched/spring-jdbc-4.2.2.RELEASE.jar
./esg-orp/lib/fetched/spring-security-acl-4.0.3.RELEASE.jar
./esg-orp/lib/fetched/spring-security-config-4.0.3.RELEASE.jar
./esg-orp/lib/fetched/spring-security-core-4.0.3.RELEASE.jar
./esg-orp/lib/fetched/spring-security-openid-4.0.3.RELEASE.jar
./esg-orp/lib/fetched/spring-security-taglibs-4.0.3.RELEASE.jar
./esg-orp/lib/fetched/spring-security-web-4.0.3.RELEASE.jar
./esg-orp/lib/fetched/spring-tx-4.2.3.RELEASE.jar
./esg-orp/lib/fetched/spring-web-4.2.3.RELEASE.jar
./esg-orp/lib/fetched/spring-webmvc-4.2.3.RELEASE.jar
./esg-orp/lib/fetched/taglibs-standard-impl-1.2.5.jar
./esg-orp/lib/fetched/taglibs-standard-spec-1.2.5.jar
./esg-orp/lib/fetched/tds-4.1.jar
./esg-orp/lib/fetched/tiles-api-2.2.2.jar
./esg-orp/lib/fetched/tiles-compat-2.2.2.jar
./esg-orp/lib/fetched/tiles-core-2.2.2.jar
./esg-orp/lib/fetched/tiles-jsp-2.2.2.jar
./esg-orp/lib/fetched/tiles-servlet-2.2.2.jar
./esg-orp/lib/fetched/tiles-template-2.2.2.jar
./esg-orp/lib/fetched/velocity-1.5.jar
./esg-orp/lib/fetched/xalan-2.7.2.jar
./esg-orp/lib/fetched/xercesImpl-2.10.0.jar
./esg-orp/lib/fetched/xml-apis-1.4.01.jar
./esg-orp/lib/fetched/xmlParserAPIs-2.6.1.jar
./esg-orp/lib/fetched/xml-resolver-1.2.jar
./esg-orp/lib/fetched/xmlsec-1.4.2.jar
./esg-orp/lib/fetched/xmltooling-1.2.2.jar
./esg-orp/lib/fetched/XSGroupRole-1.0.0.jar
./esg-orp/lib/ivy-2.3.0.jar
./esg-publisher/lib/ivy-2.1.0.jar
./esg-search/dist/esg-search-4.8.4.jar
./esg-search/dist/esg-search-common-4.8.4.jar
./esg-search/dist/esg-search-connector-4.8.4.jar
./esg-search/dist/esg-search-fe-4.8.4.jar
./esg-search/dist/esg-search-test-4.8.4.jar
./esg-search/lib/fetched/activation-1.1.jar
./esg-search/lib/fetched/annotations-1.0.0.jar
./esg-search/lib/fetched/ant-1.7.0.jar
./esg-search/lib/fetched/ant-launcher-1.7.0.jar
./esg-search/lib/fetched/aopalliance-1.0.jar
./esg-search/lib/fetched/asm-3.0.jar
./esg-search/lib/fetched/asm-tree-3.0.jar
./esg-search/lib/fetched/avalon-framework-4.1.5.jar
./esg-search/lib/fetched/backport-util-concurrent-3.1.jar
./esg-search/lib/fetched/bcel-5.1.jar
./esg-search/lib/fetched/blueprint-parser-1.3.1.jar
./esg-search/lib/fetched/cobertura-1.8.jar
./esg-search/lib/fetched/cobertura-1.9.4.jar
./esg-search/lib/fetched/commons-beanutils-1.9.2.jar
./esg-search/lib/fetched/commons-cli-1.2.jar
./esg-search/lib/fetched/commons-codec-1.9.jar
./esg-search/lib/fetched/commons-collections-3.2.1.jar
./esg-search/lib/fetched/commons-dbcp-1.4.jar
./esg-search/lib/fetched/commons-dbutils-1.3.jar
./esg-search/lib/fetched/commons-digester-2.0.jar
./esg-search/lib/fetched/commons-fileupload-1.3.1.jar
./esg-search/lib/fetched/commons-httpclient-3.1.jar
./esg-search/lib/fetched/commons-io-2.4.jar
./esg-search/lib/fetched/commons-jelly-tags-log-1.0.jar
./esg-search/lib/fetched/commons-lang-2.5.jar
./esg-search/lib/fetched/commons-logging-1.2.jar
./esg-search/lib/fetched/commons-pool-1.5.4.jar
./esg-search/lib/fetched/coreplugin-1.0.0.jar
./esg-search/lib/fetched/cxf-core-3.1.4.jar
./esg-search/lib/fetched/cxf-rt-frontend-jaxrs-3.1.4.jar
./esg-search/lib/fetched/cxf-rt-transports-http-3.1.4.jar
./esg-search/lib/fetched/dom4j-1.6.1.jar
./esg-search/lib/fetched/el-api-1.0.jar
./esg-search/lib/fetched/esgf-node-manager-accesslog-client-0.7.16.jar
./esg-search/lib/fetched/esgf-node-manager-common-0.7.16.jar
./esg-search/lib/fetched/esgf-node-manager-connector-0.7.16.jar
./esg-search/lib/fetched/esgf-node-manager-filters-0.7.16.jar
./esg-search/lib/fetched/esgf-security-2.7.6.jar
./esg-search/lib/fetched/esgf-security-test-2.7.6.jar
./esg-search/lib/fetched/esg-orp-2.8.10.jar
./esg-search/lib/fetched/esg-orp-test-2.8.10.jar
./esg-search/lib/fetched/findbugs-1.0.0.jar
./esg-search/lib/fetched/findbugs-ant-1.0.0.jar
./esg-search/lib/fetched/findbugsGUI-1.0.0.jar
./esg-search/lib/fetched/geronimo-jms_1.1_spec-1.0.jar
./esg-search/lib/fetched/geronimo-jta_1.1_spec-1.1.1.jar
./esg-search/lib/fetched/geronimo-stax-api_1.0_spec-1.0.1.jar
./esg-search/lib/fetched/guice-2.0.jar
./esg-search/lib/fetched/hessian-4.0.7.jar
./esg-search/lib/fetched/httpclient-4.5.1.jar
./esg-search/lib/fetched/httpcore-4.4.3.jar
./esg-search/lib/fetched/icu4j-2.6.1.jar
./esg-search/lib/fetched/javaee-api-5.0-2.jar
./esg-search/lib/fetched/javax.annotation-api-1.2.jar
./esg-search/lib/fetched/javax.persistence-2.0.5.jar
./esg-search/lib/fetched/javax.servlet-api-3.1.0.jar
./esg-search/lib/fetched/javax.ws.rs-api-2.0.1.jar
./esg-search/lib/fetched/jaxb-api-2.2.jar
./esg-search/lib/fetched/jaxb-impl-2.2.jar
./esg-search/lib/fetched/jaxb-xjc-2.2.jar
./esg-search/lib/fetched/jaxen-1.1.3.jar
./esg-search/lib/fetched/jcip-annotations-1.0.jar
./esg-search/lib/fetched/jcl-over-slf4j-1.6.4.jar
./esg-search/lib/fetched/jdom-1.0.jar
./esg-search/lib/fetched/jdom-2.0.2.jar
./esg-search/lib/fetched/jline-0.9.94.jar
./esg-search/lib/fetched/joda-convert-1.1.jar
./esg-search/lib/fetched/joda-time-2.0.jar
./esg-search/lib/fetched/jsp-api-2.1.jar
./esg-search/lib/fetched/junit-4.8.1.jar
./esg-search/lib/fetched/log4j-1.2.17.jar
./esg-search/lib/fetched/logkit-1.0.1.jar
./esg-search/lib/fetched/lucene-analyzers-2.9.1.jar
./esg-search/lib/fetched/lucene-core-2.9.1.jar
./esg-search/lib/fetched/lucene-highlighter-2.9.1.jar
./esg-search/lib/fetched/lucene-memory-2.9.1.jar
./esg-search/lib/fetched/lucene-misc-2.9.1.jar
./esg-search/lib/fetched/lucene-queries-2.9.1.jar
./esg-search/lib/fetched/lucene-snowball-2.9.1.jar
./esg-search/lib/fetched/lucene-spellchecker-2.9.1.jar
./esg-search/lib/fetched/mail-1.4.4.jar
./esg-search/lib/fetched/nekohtml-1.9.20.jar
./esg-search/lib/fetched/netcdf-4.0.jar
./esg-search/lib/fetched/opendap-2.2.2.jar
./esg-search/lib/fetched/openid4java-0.9.6.jar
./esg-search/lib/fetched/openid4java-nodeps-0.9.6.jar
./esg-search/lib/fetched/opensaml-2.3.2.jar
./esg-search/lib/fetched/openws-1.3.1.jar
./esg-search/lib/fetched/org.apache.aries.blueprint.api-1.0.0.jar
./esg-search/lib/fetched/org.apache.aries.blueprint.core-1.0.0.jar
./esg-search/lib/fetched/org.apache.aries.proxy.api-1.0.0.jar
./esg-search/lib/fetched/org.apache.aries.quiesce.api-1.0.0.jar
./esg-search/lib/fetched/org.apache.aries.util-1.0.0.jar
./esg-search/lib/fetched/org.osgi.compendium-4.2.0.jar
./esg-search/lib/fetched/org.osgi.core-4.2.0.jar
./esg-search/lib/fetched/oro-2.0.8.jar
./esg-search/lib/fetched/portlet-api-1.0.jar
./esg-search/lib/fetched/postgresql-8.4-703.jdbc3.jar
./esg-search/lib/fetched/regexp-1.2.jar
./esg-search/lib/fetched/retrotranslator-runtime-1.2.7.jar
./esg-search/lib/fetched/rome-1.5.0.jar
./esg-search/lib/fetched/rome-utils-1.5.0.jar
./esg-search/lib/fetched/serializer-2.9.1.jar
./esg-search/lib/fetched/servlet-api-2.5.jar
./esg-search/lib/fetched/slf4j-api-1.7.12.jar
./esg-search/lib/fetched/slf4j-log4j12-1.6.4.jar
./esg-search/lib/fetched/solr-commons-csv-1.4.0.jar
./esg-search/lib/fetched/solr-core-1.4.0.jar
./esg-search/lib/fetched/solr-solrj-1.4.0.jar
./esg-search/lib/fetched/spring-aop-4.2.3.RELEASE.jar
./esg-search/lib/fetched/spring-beans-4.2.3.RELEASE.jar
./esg-search/lib/fetched/spring-context-4.2.3.RELEASE.jar
./esg-search/lib/fetched/spring-context-support-4.2.3.RELEASE.jar
./esg-search/lib/fetched/spring-core-4.2.3.RELEASE.jar
./esg-search/lib/fetched/spring-expression-4.2.3.RELEASE.jar
./esg-search/lib/fetched/spring-jdbc-4.2.2.RELEASE.jar
./esg-search/lib/fetched/spring-security-acl-4.0.3.RELEASE.jar
./esg-search/lib/fetched/spring-security-config-4.0.3.RELEASE.jar
./esg-search/lib/fetched/spring-security-core-4.0.3.RELEASE.jar
./esg-search/lib/fetched/spring-security-openid-4.0.3.RELEASE.jar
./esg-search/lib/fetched/spring-security-taglibs-4.0.3.RELEASE.jar
./esg-search/lib/fetched/spring-security-web-4.0.3.RELEASE.jar
./esg-search/lib/fetched/spring-tx-4.2.3.RELEASE.jar
./esg-search/lib/fetched/spring-web-4.2.3.RELEASE.jar
./esg-search/lib/fetched/spring-webmvc-4.2.3.RELEASE.jar
./esg-search/lib/fetched/stax2-api-3.1.4.jar
./esg-search/lib/fetched/stax-api-1.0.1.jar
./esg-search/lib/fetched/taglibs-standard-impl-1.2.5.jar
./esg-search/lib/fetched/taglibs-standard-spec-1.2.5.jar
./esg-search/lib/fetched/tds-4.1.jar
./esg-search/lib/fetched/tiles-api-2.2.2.jar
./esg-search/lib/fetched/tiles-compat-2.2.2.jar
./esg-search/lib/fetched/tiles-core-2.2.2.jar
./esg-search/lib/fetched/tiles-jsp-2.2.2.jar
./esg-search/lib/fetched/tiles-servlet-2.2.2.jar
./esg-search/lib/fetched/tiles-template-2.2.2.jar
./esg-search/lib/fetched/validation-api-1.1.0.Final.jar
./esg-search/lib/fetched/velocity-1.5.jar
./esg-search/lib/fetched/woodstox-core-asl-4.4.1.jar
./esg-search/lib/fetched/wstx-asl-3.2.7.jar
./esg-search/lib/fetched/xalan-2.7.2.jar
./esg-search/lib/fetched/xercesImpl-2.10.0.jar
./esg-search/lib/fetched/xml-apis-1.4.01.jar
./esg-search/lib/fetched/xmlParserAPIs-2.6.2.jar
./esg-search/lib/fetched/xml-resolver-1.2.jar
./esg-search/lib/fetched/xmlschema-core-2.2.1.jar
./esg-search/lib/fetched/xmlsec-1.4.2.jar
./esg-search/lib/fetched/xmltooling-1.2.2.jar
./esg-search/lib/fetched/xom-1.0.jar
./esg-search/lib/fetched/XSGroupRole-1.0.0.jar
./esg-search/lib/ivy-2.3.0.jar


### ESGF 2.2.3 - Released - Feb 15 2016

https://github.com/ESGF/esgf-installer/files/165420/ESGF-2.2.3-ReleaseNoteandManifests.pdf

### ESGF 2.2 - Released - Dec 15 2015

Here are the release notes and manifests, for versions 2.0, 2.1 and 2.2. 
[https://github.com/ESGF/esgf-installer/files/63424/ESGF-2.2-relnotes.pdf](https://github.com/ESGF/esgf-installer/files/63424/ESGF-2.2-relnotes.pdf)  

### ESGF 1.8.1 - Released - March 11 2015

#### esg-search (wget script)

- included new -T flag to explicitly make it use TLSv1 when communicating with ORP. This is required for earlier versions of wget ( <= 1.12 ) when communicating with sites which only support TLSv1.
- Added workaround for wget 1.11.4 as it fails to execute final redirect back to data url following sign in with -H. This fix is compatible with later versions of wget.
- Added support for additional environment variable ESGF_WGET_OPTS. This can be used in the conjunction with -H to globally add additional wget options. For expert use only!

#### esgf-installer

- uvcdat alternative cloning protocol changed from http to https
- Ferret and LAS archives will be downloaded from ESGF dist mirrors instead of FTP @NOAA
- Version check in new installation controller
- keystore.alias can be specified in esgf.properties (Fixes https://github.com/ESGF/esgf-installer/issues/32)

### ESGF 1.8 - Released - February 27 2015

#### esgf-installer

- Installation of git and curl using a RPM
- Implementation of new component installation script standard arguments
- Global variables move from esg-node to esg-init
- Global functions move from esg-node to esg-functions
- New LAS installer
- New CoG installer

#### esg-security, esg-orp, esgf-idp

- OpenID selector

#### esgf-publisher

- esgscan_directory reports an error when failure to scan
- "--nodbwrite" option for esgpublish enables a "dry run" to read file headers
- Additional utility scripts: metasynchro.py, gen_versions.py, add_checksums_to_map.sh (see README)

#### LAS

- LAS 8.3

#### CoG

- CoG implementation running on port 8000

### ESGF 1.7.2 - Released - September 15 2014

#### esgf-installer
- Add targeted search query substitution for pam_pgsql.conf to prevent unauthorized credential retrievals. The regex in esg-globus and the file template (etc_pam_pgsql.conf) on the dist servers were modified.
- issues fixed: 47,48,49,50 

#### esgf-getcert
- Unnecessary clobbering of .MyProxyLogon file is now avoided

#### esg-search
- Fixes problem with missing authorization for publishing operations.
- Better handling of HTTP connections. 

#### esg-orp
- IP ranges authentication feature
- Closing idle connections

### ESGF 1.7.1 - Released July 10th 2014

#### esgf-installer

- New static files master storage system at IPSL and BADC
Installer now fetches the distrib binaries from distrib-coffee.ipsl.jussieu.fr/pub/esgf/ (master) or dist.ceda.ac.uk/esgf (mirror)

#### esg-search

- Improving the ability to read static meta data from property files.
- Inserting new PublishingServiceClient.
- Working on HDF parsing.
- Adding "dataSize" attribute parsed from files.
- Avoiding double entries for 'size'.

#### esgf-publisher-resources

- Allowing for more then one 'experiment_family' value.

#### esgf-web-fe

- Adding data.meteo.unican.es to the list of nodes

### ESGF 1.7.0 - Released May 7th 2014

#### esgf-installer

- Bugfixes
  - Tomcat pwd set to /esg/config/.esgf_pass if file exists
  - Ferret FTP urls updated
  - Complete lmxl setup during esgcet setup itself
  - Tomcat default webapps are useless and now well deleted after installation

- New Features
  - Installer scripts will be fetched from github

#### esgf-node-manager

- Bugfixes
  - MountedPathResolver sort fix. ESGF could not mount several thredds_dataset_roots

#### esgf-web-fe

- Bugfixes
  - Data sets published without tracking id or checksum can now be displayed
  - White spaces in user registration allowed
  - .-_ in user registration fields allowed
  - All wiki links updated
  - access types (WGET, Globus Online) are now well displayed on data cart when using "Add All Displayed to Datacart"


#### esg-search

- Bugfixes
  - Fixing bug in wget controller that prevents downloads when more than one endpoint is availbale

- New Features
  - Exorcise wget template of rainbow

#### esgf-artifacts

- New features
  - This is a new repository hosting ESGF artifacts used at build time

#### All components

- New Features
  - New ant targets for ESGF build and artifacts publication processes