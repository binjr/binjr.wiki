# SSL/TLS and Certificates issues

*  If a certificate validation fails because a root CA certificate cannot be found in the certification path, you may need to import it into the JVM's trusted CA store (Of course, ___do that only if you trust that CA___) :

    `    keytool -importcert -alias startssl -keystore $JAVA_HOME/jre/lib/security/cacerts -storepass changeit -file [myCaCert.der]`

# Kerberos authentication issues

* Enable kerberos debug information for easier troubleshooting:

        `    -Dsun.security.krb5.debug=true`

* Make sure the information in krb5.ini/krb5.conf is correct.

  To override the default location for the krb5 configuration file, use:

        `    -Djava.security.krb5.conf=[PathTo]/krb5.conf`

        Refer to http://web.mit.edu/kerberos/krb5-1.4/krb5-1.4.1/doc/krb5-admin/krb5.conf.html for reference on how to configure Kerberos 5.

* If you need to override the JAAS login configuration, use the following propoerty to target the new config file:
        
        `    -Djava.security.auth.login.config=[PathTo]/jaas_login.conf`

* If configuration is correct and a TGT (Ticket granting Ticket) is present in Kerberos credential cache but Single Sign On still fails (e.g. you are prompted with request for credentials), you may need to refresh the cache's ticket using `kinit`.
 If you're facing that issue under Windows, you may want to clear Java's specific ticket cache if it exists (by default `%USERPROFILE%\krb5cc_[username]`) to ensure TGT is retrieve from the LSA (Local Security Authority) instead.

* If authentication still fails, including after you've provided a set a valid credentials and you're sure the configuration is correct, it might be because you're current JVM is not capable of handling the encryption type requested by the KDC. 
  
  In this case you may need to install the JCE (Java Cryptographic Extensions) ) Unlimited Strength Jurisdiction Policy Files from your JVM's vendor.

