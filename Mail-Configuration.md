The configuration file for the mail server is separated into three parts:
* The configuration for the payment system (`moneytransfer`) for sending e-mails to crowdworkers.
* The configuration for the payment system (`moneyReceiver`) to fetch gift codes.
* The configuration for the notifications (`notifications`) that can be created e.g. in the control-ui.

**[Sample Configuration](https://github.com/coolcrowd/object-service/blob/master/src/main/resources/config.sample.yml)**

##### `moneytransfer` & `notifications`

| Value      | Description
|:-----------|:-----------
| `protocol` | If using SSL `smtps`, otherwise `smtp`, will automatically use StartTLS.
| `from`     | E-mail address to send mails from, may be the same value as `auth.credentials.user`
| `auth.server`               | The mail server's address
| `auth.port`                 | The port the mail server uses
| `auth.credentials.user`     | Username to log in to the mail server
| `auth.credentials.password` | Password to log in to the mail server

##### `moneyReceiver`

| Value      | Description
|:-----------|:-----------
| `protocol` | `imap` or `pop3`, with SSL `imaps` or `pop3s`
| `auth.server`               | The mail server's address
| `auth.port`                 | The port the mail server uses
| `auth.credentials.user`     | Username to log in to the mail server
| `auth.credentials.password` | Password to log in to the mail server