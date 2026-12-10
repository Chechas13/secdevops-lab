# P1.6: Why we bind to localhost

> Task E1-02, Francisco. Our `docker-compose.yml` publishes `"127.0.0.1:3000:3000"`.

1. Juice Shop is vulnerable on purpose (SQL injection, XSS, weak JWTs), so anyone who can reach port 3000 can attack it and, through it, our machine.
2. Publishing on `0.0.0.0` (the default for `"3000:3000"`) would expose it to everyone on the same LAN or Wi-Fi, and Docker's port publishing writes its own firewall rules, so the host firewall does not block it.
3. With `127.0.0.1` the traffic never leaves the laptop: this is why the threat model marks "HTTP interception" on the HTTP requests flow as **Mitigated** (in production it would still need HTTPS).
