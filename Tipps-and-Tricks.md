
## Reference infos
### How to get a certificate or renew it for cloudfront distribution:
request cert:
certbot-auto certonly --manual --preferred-challenges=dns -d sesummit20.net -d *.sesummit20.net
renew cert (on the same host where requested)
certbot-auto certonly --manual --preferred-challenges=dns -d sesummit20.net -d *.sesummit20.net