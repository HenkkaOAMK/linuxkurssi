# Week 6

## Links

### Week 6 Page

http://195.148.21.231/viikko6/

### SearXNG

http://195.148.21.231/salainenhakukone/

### HTTPS Virtual Host

https://srv006.dyn.oulu.net

### HTTP Virtual Host

http://fip-195-148-21-231.kaj.poutavm.fi

## Docker

Docker was installed and the official
searxng:latest container was deployed.

## Reverse Proxy

Nginx forwards requests from:

/salainenhakukone/

to the Docker container running on port 8080.

## DNS

srv006.dyn.oulu.net points to:

195.148.21.231

## HTTPS

HTTPS was enabled using the provided wildcard certificate.
