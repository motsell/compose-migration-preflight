# Docker Compose migration preflight skill

Moving a Docker Compose project to another directory can change which named volume it opens. For example, a project called `shop` uses `shop_data`, while the same YAML under `shop-new` uses `shop-new_data`. PostgreSQL can start with an empty replacement volume while the original volume sits idle on disk. Conversely, setting an explicit `name:` or `external: true` disables project prefixing on the same Docker engine, which can attach two environments to the same storage.

This standalone skill package (`MIT-0`) provides a read-only preflight checklist in [SKILL.md](SKILL.md) for reviewing two sanitized, normalized `docker compose config --format json` snapshots before a cutover or stack split. It ships no executable scripts, makes no network calls, and never runs commands on your hosts.

Remove credentials, tokens, and connection secrets from local JSON snapshots before reading them with any skill or tool. Matching configuration names alone cannot prove that data was restored.

## Companion tools and references

- Compare sanitized snapshots locally in the [browser checklist (EN)](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=repository&utm_campaign=compose_preflight_wave6_20261218&utm_content=readme_en) or [проверка в браузере (RU)](https://motsell.com/tools/motsell-compose-check.html?utm_source=github&utm_medium=repository&utm_campaign=compose_preflight_wave6_20261218&utm_content=readme_ru).
- Run the offline CLI from [motsell/compose-check](https://github.com/motsell/compose-check) (`@motsell/compose-check@0.2.1`, MIT licensed).
- Rehearse the empty-volume failure mode and isolated PostgreSQL restore in a disposable Linux VM with [motsell/compose-migration-lab](https://github.com/motsell/compose-migration-lab).
- Estimate destination disk space for OS, images, dumps, restored database pages, and WAL headroom with the [disk sizing worksheet (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=repository&utm_campaign=compose_preflight_wave6_20261218&utm_content=disk_fit_en#migration-disk-fit) or [калькулятор диска (RU)](https://motsell.com/ru/vps-docker?utm_source=github&utm_medium=repository&utm_campaign=compose_preflight_wave6_20261218&utm_content=disk_fit_ru#migration-disk-fit).

No purchase is required to use this skill or the companion tools. MOTSELL operates self-managed Linux KVM VPS hosting in Germany and Finland.

## License

MIT No Attribution (`MIT-0`). See [LICENSE](LICENSE).
