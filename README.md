# Week 6: Docker, DNS and HTTPS

SearXNG in Docker, Nginx reverse proxying, dynamic DNS,
a wildcard TLS certificate and two virtual websites.

## Live websites

- [Week 6 documentation](https://srv033.dyn.oulu.net/viikko6/)
- [SearXNG through the IP address](http://95.217.237.75/salainenhakukone)
- [HTTPS website](https://srv033.dyn.oulu.net/)
- [Separate HTTP website](http://95-217-237-75.sslip.io/)

## Docker screenshots

- [Running containers](assets/Docker_compose_ps.png)
- [Resource usage](assets/Docker_compose_stats.png)

## Virtual hosts

Both sites run on the same Linux server using Nginx.

- HTTPS document root: /var/www/viikko1/public
- HTTP document root: /var/www/viikko6-http

The sites display different HTML content.

## Hosting note

This project uses a non-CSC server. The sslip.io hostname
substitutes for CSC's supplied hostname.
