# Laravel + Docker Local Development Demo

A reproducible, containerized local development setup for **Laravel** using **Docker**, documented step-by-step for Windows and cross-platform teams.

---

## Overview (For Non-Technical Reviewers)

Setting up PHP, databases, and web servers manually on each developer's laptop often leads to *"it works on my machine"* bugs. Docker packages the exact runtime environment into containers so any developer can spin up the application consistently in minutes.

---

## Technical Notes & Reference

- Demonstrates running a Laravel application inside Docker containers on Windows (WSL2 / Docker Desktop).
- Includes environment setup notes, container workflow commands, and configuration references.
- Originally inspired by and credited to [this Laravel Docker guide](https://medium.com/@chewysalmon/laravel-docker-development-setup-an-updated-guide-72842dfe8bdf).

---

## Quick Start

```bash
# Clone the repository
git clone https://github.com/Dionnie/laravel-docker-demo.git
cd laravel-docker-demo

# Build and start containers
docker compose up -d --build
```
