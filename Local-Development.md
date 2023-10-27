# Requirements

- Node.js 18 (https://nodejs.org/en/download)
- PNPM (https://pnpm.io/installation)
- Podman (https://podman.io/docs/installation) or Docker (https://docs.docker.com/get-docker/)
- Azure Service Bus Queue (https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-queues-topics-subscriptions)
- Azurite in, e.g., VS Code (https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azurite?tabs=visual-studio)

# Development Domains and Port-Forwarding

The KlickerUZH runs on domains in local development (using localhost or IPs will cause many random issues with, e.g., Edu-ID log-in or cookie authentication). These domains need to be added to `/etc/hosts` such that they refer to the local machine and are not resolved through the internet.

- Linux/Mac: Add local domain entries to `/etc/hosts`
```
127.0.0.1	api.klicker.com
127.0.0.1	pwa.klicker.com
127.0.0.1	manage.klicker.com
127.0.0.1	control.klicker.com
127.0.0.1	auth.klicker.com
127.0.0.1	func-responses.klicker.com
127.0.0.1	func-response-processor.klicker.com
```

To enable all the KlickerUZH services to be reachable in parallel, we access them through a Traefik proxy running in a container (see `docker-compose.yml`). The proxy expects traffic on port 8088 on the localhost, which is not optimal, as we want to use `manage.klicker.com` to access a site, not `manage.klicker.com:8088`. Therefore, port forwarding is being set-up from port 80 to port 8088 on localhost.

- Mac: Create a file at `/etc/pf.anchors/com.klicker.pf`
```
# Forward port 80 to 8088 for local domains
rdr pass on lo0 inet proto tcp from any to self port 80 -> 127.0.0.1 port 8088
rdr pass on en0 inet proto tcp from any to any port 80 -> 127.0.0.1 port 8088
rdr pass on en1 inet proto tcp from any to any port 80 -> 127.0.0.1 port 8088
```
- Mac: Add the following lines to `/etc/pf.conf`
```
rdr-anchor "port80"
load anchor "port80" from "/etc/pf.anchors/com.klicker"
```
- Mac: Run `sudo pfctl -ef /etc/pf.conf`