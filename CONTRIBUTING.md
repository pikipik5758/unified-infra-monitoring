# Contributing

Thanks for your interest. This is a learning project and every kind of contribution is welcome: bug reports, ideas, documentation fixes, new dashboards and alert rules.

## Ground rules

- Never commit secrets (tokens, passwords, SNMP communities). Use `.env` and the `secrets/` folders, which are git-ignored.
- Keep published ports bound to `127.0.0.1` unless there is a good reason.
- Explain what you changed and why in the pull request, with a screenshot if it affects a dashboard.

## Before opening a pull request

```bash
cd compose && docker compose config -q
docker run --rm -v "$PWD/../alerts:/alerts:ro" --entrypoint promtool prom/prometheus:v3.16.0 check rules /alerts/rules.yml /alerts/network-rules.yml
```

## Ideas that would help

- SNMPv3 instead of v2c
- Router CPU and memory through a custom SNMP module
- A dead man's switch alert to an external heartbeat service
- Log collection
- More alert rules and dashboards for other devices

## How

1. Fork the repository
2. Create a branch for your change
3. Open a pull request
