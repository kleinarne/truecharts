---
title: Installation
---

## Before installing

- Replace `dependencies.postgresql.depconfig.password`; its default is the visible placeholder `PLACEHOLDERPASSWORD`.
- The default PostgreSQL `operator` mode requires the CloudNativePG operator. Set `dependencies.postgresql.mode` to `standalone` to deploy PostgreSQL without that operator.
- Configure a primary ingress or route. Without one, Forgejo uses `127.0.0.1` in its public URL and SSH clone URLs.
- Git over SSH uses the separate `ssh` Service on port `2222`. Expose that Service through your cluster's Service or load-balancer configuration.

## First sign-in

The installer is locked and registration is initially open. The first registered user becomes the administrator. After creating that account, set `workload.main.podSpec.containers.main.env.FORGEJO__service__DISABLE_REGISTRATION` to `"true"` and upgrade the release to disable public registration.

## Persistence

The `data` volume is mounted at `/var/lib/gitea` and contains the configuration, repositories, logs, sessions, and generated secret keys. Back up this volume and the PostgreSQL database together.
