> A personal learning repository documenting my hands-on journey through NGINX — from installation to production-style configurations.

![NGINX](https://img.shields.io/badge/NGINX-009639?style=for-the-badge&logo=nginx&logoColor=white)
![OpenSSL](https://img.shields.io/badge/OpenSSL-721412?style=for-the-badge&logo=openssl&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

---

## About This Repo

This is my personal reference and knowledge base for NGINX with help of Abhishek sir. I built this as I worked through each concept hands-on — every section includes real commands, working configs, and notes I wrote myself while doing the demos.

If you're learning NGINX too, feel free to explore — but the primary purpose of this repo is to document **what I've learned and applied**.

---

## What I Covered

| #   | Topic                                                           | Description                                                                  | Status  |
| --- | --------------------------------------------------------------- | ---------------------------------------------------------------------------- | ------- |
| 1️⃣  | [Introduction to NGINX](./01-getting-started.md)                | What NGINX is, why it's used in DevOps, and how to install it                | ✅ Done |
| 2️⃣  | [NGINX as a Web Server](./02-nginx-as-web-server.md)            | Serving static websites, understanding `root` vs `alias` directives          | ✅ Done |
| 3️⃣  | [NGINX as a Reverse Proxy](./03-nginx-as-reverse-proxy.md)      | Forwarding traffic to backend apps with a production-style setup             | ✅ Done |
| 4️⃣  | [Load Balancing](./04-nginx-as-load-balancer.md)                | Distributing requests across multiple backends using round-robin and IP hash | ✅ Done |
| 5️⃣  | [SSL/TLS with Self-Signed Certs](./05-nginx-with-ssl-or-tls.md) | Adding HTTPS to local/test environments using OpenSSL                        | ✅ Done |

---

## Key Concepts Learned

- **Web Server** — Configuring NGINX to serve static files, understanding the difference between `root` and `alias`
- **Reverse Proxy** — Proxying requests to upstream Node.js / backend apps, setting proper headers (`X-Real-IP`, `X-Forwarded-For`)
- **Load Balancing** — Round-robin (default), IP hash, and weighted load distribution across multiple server instances
- **SSL/TLS** — Generating self-signed certificates with OpenSSL, configuring HTTPS blocks, and HTTP → HTTPS redirects

---

## Each Section Includes

- ✅ My personal markdown notes
- ✅ Real terminal commands I ran
- ✅ Working NGINX configuration snippets
- ✅ Step-by-step demos reproducible on any local machine

---

## Tools & Environment

| Tool        | Purpose                                 |
| ----------- | --------------------------------------- |
| NGINX       | Core web server / proxy                 |
| OpenSSL     | Generating self-signed SSL certificates |
| Linux / WSL | Environment used for all demos          |
| VS Code     | Writing notes and configs               |

---

## How to Use These Notes

Each `.md` file is a self-contained section. Start from [01-getting-started.md](./01-getting-started.md) if you're new, or jump to any section directly.

---

_Built as part of my DevOps learning path — documented everything as I went._
