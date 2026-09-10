# Prometheus in a homelab

This repo is my personal configuration for using prometheus
on my homelab with docker-compose.
Prometheus is an open-source systems monitoring and alert toolkit.
The
[prometheus docs](https://prometheus.io/docs/introduction/overview/)
are pretty good and can explain a bit more about what that
means.

## Services

This version is prometheus is configured to scrape every service
which has a `/metrics` endpoint available on its docker network.
See the `prometheus.yml` config for those services.

## Access

This has been set up to be accessed from behind Traefik.
To access without Traefik, port `9090:9090` will need to be exposed.
