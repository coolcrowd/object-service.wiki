The configuration file for the mail server is separated into three parts: The configuration for the payment system (moneytransfer), when sending mails to crowdworkers, the configuration for the payment system (moneytransferReceiver) to fetch new giftcodes from a mailserver and parse them and the configuration for the notifications, the user creates in the Control-UI.
The configurations for moneytransfer and notifications are similar to configure.

### Moneytransfer & notifications
Protocol: The protocol to send mails (e.g. smtp). Add 's' at the end, if the server uses SSL (e.g. smtps)  
Server: The mail server for the given protocol  
Port: The port, the mail server uses  
User: Username to log in on mail server  
Password: Password to log in on mail server  

### MoneyReceiver
Protocol: The procotol to receive mails (e.g. imap or pop3). Add 's' at the end, if the server uses SSL (e.g. imaps or pop3s).  
Inbox: The name of the folder, to use to fetch the mails from (at most mail servers: 'INBOX')  
Server: The mail server for the given protocol  
Port: The port, the mail server uses  
User: Username to log in on mail server  
Password: Password to log in on mail server  
