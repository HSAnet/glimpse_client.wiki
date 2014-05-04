## HTTP Header
* Header always set X-Frame-Options DENY
* Header always set X-XSS-Protection: "1; mode=block"
* Header always set X-Content-Type-Options: nosniff
* Header always set Strict-Transport-Security "max-age=31536000"

## Webserver configuration
https://bettercrypto.org/static/applied-crypto-hardening.pdf
### Modules
* SPDY (https://developers.google.com/speed/spdy/mod_spdy/)
* PageSpeed? (https://developers.google.com/speed/pagespeed/module?hl=de)

### HTTP
* redirect with 301 (Moved Permanently) to https

### HTTPS

* DHE or ECDHE only
* API only TLS?
* Website only TLS?