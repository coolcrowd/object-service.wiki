#Mail Configuration

The configuration of the object-service needs two config files: the general yaml-config and a special configuration file for the mail server. 

The configuration file for the mail server is separated into three parts: A general configurations about the protocols to use, the configuration for receiving (via imap or pop3) and the configuration for sending mails (via smtp).

## General configuration:

Example configuration: 
<pre><code>mail.store.protocol:pop3    //or imap
mail.transport.protocol:smtp</pre></code>  

More details: https://javamail.java.net/nonav/docs/api/

## Store configuration:  

### IMAP:  
Example Configuration:  
<pre><code>mail.imap.host:imap.gmail.com  
mail.imap.port:993  
mail.imap.ssl.enable:true  </pre></code>
More details: https://javamail.java.net/nonav/docs/api/com/sun/mail/imap/package-summary.html

### POP3:  
Example Configuration:  
<pre><code>mail.pop3.host:pop3.gmail.com'   
'mail.pop3.port:993'  
'mail.pop3.ssl.enable:true'</pre></code>
More details: https://javamail.java.net/nonav/docs/api/com/sun/mail/pop3/package-summary.html

## Transport configuration:  
Example Configuration:
<pre><code>
'mail.smtp.host:smtp.gmail.com'  
'mail.smtp.port:587'  
'mail.smtp.auth:true'  
'mail.smtp.starttls.enable:true'  
'mail.smtp.tls:true'  
'mail.smtp.ssl.checkserveridentity:true'  </pre></code>
More details: https://javamail.java.net/nonav/docs/api/com/sun/mail/smtp/package-summary.html

