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

Docker was installed and the official searxng:latest container was deployed.

## Reverse Proxy

Nginx was configured as a reverse proxy.

Requests to: http://195.148.21.231/salainenhakukone/
are forwarded to the SearXNG Docker container running on port 8080.

Additional Nginx proxy rules were configured for SearXNG static resources, allowing the search interface to function correctly 
through the reverse proxy.

## DNS

srv006.dyn.oulu.net points to:
195.148.21.231

## HTTPS

HTTPS was enabled using the provided wildcard certificate.
