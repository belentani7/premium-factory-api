# premium-factory-api

Herramienta CLI de Python para inventariar repositorios GitHub, planificar lotes, registrar evidencia y ejecutar cambios controlados. No es una aplicación web estática.

## Código y requisitos

- Python 3.12 (versión utilizada por el workflow CI).
- `pfcli.py` — entrada CLI.
- `pf/` — cliente GitHub, planificación, ejecución, auditoría y checkpoints.
- `tests/` — pruebas unitarias, incluyendo un GitHub simulado.
- `config.example.json` — ejemplo de configuración.

## Verificación local (sin cambios en repositorios)

```bash
python pfcli.py --help
python -m unittest discover -s tests -v
```

El comando `run` funciona en dry-run por defecto. No ejecutar `--apply` sin revisar el lote, los permisos, los cambios y la configuración: esa opción puede realizar commits sobre ramas principales. No colocar tokens en archivos versionados ni en argumentos que queden en el historial del shell.

## Recuperación

El código proviene de la rama existente `feat/codex-build-real-html-20261103` (commit `09083985beec9ca81abbc2ca46a05a61e006cfb6`). La rama predeterminada actual se conserva. El resultado de las pruebas de esta recuperación está pendiente de CI.

## Licencia

MIT; ver `LICENSE`.
