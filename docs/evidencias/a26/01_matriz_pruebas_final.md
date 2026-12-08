# Matriz de Pruebas Final — Proyecto Ansible UAA (A1–A26)

| ID / Actividad | Componente Evaluado | Playbook / Comando | Resultado Verificado | Evidencia en Repositorio |
|---|---|---|---|---|
| A1–A17 | Baseline inicial, SSH llaves, rol base, Apache, Pro, Landscape, inventario | `aplicar_base.yml`, `deploy_web.yml`, `inventario.yml` | Aprobado (baseline consolidado) | `README.md`, `playbooks/` |
| A18 | Endurecimiento SSH (`01-ansible-hardening.conf`) y acceso `automatizacion` | `playbooks/endurecer_ssh.yml` | `OK` (`PasswordAuthentication no`, `PermitRootLogin no`) | `docs/evidencias/a18/` |
| A19 | Endurecimiento Apache y healthcheck HTTP 200 + cabeceras seguras | `playbooks/deploy_web.yml` (`roles/apache`) | `OK` (HTTP 200, `nosniff`, `SAMEORIGIN`, 2da corrida `changed=0`) | `docs/evidencias/a19/` |
| A20 | Respaldo y recuperación MariaDB (`srv-db-01`) | `deploy_mariadb.yml` | **En espera** (VM BD pausada) | N/A (`En espera`) |
| A21 | Gestión Ubuntu Pro y Landscape sanitizados | `playbooks/ubuntu_pro.yml`, `playbooks/landscape.yml` | `OK` (Pro adjunto, Landscape registrado, sin secretos) | `docs/evidencias/a21/` |
| A22 | Playbook maestro sin carga accidental de secretos | `playbooks/site.yml` | `OK` (`failed=0`, `unreachable=0`, 2da corrida `changed=0`) | `docs/evidencias/a22/` |
| A23 | Automatización de respaldos dependiente de BD | — | **En espera** (plan parcial documentado para `web`/`management`) | N/A (`En espera`) |
| A24 | Pruebas automáticas de regresión (estado sano + fallo inducido) | `playbooks/regresion.yml` | `OK` en sano (`changed=0`); `FAILED` (`EXIT_CODE=2`) al detener Apache | `docs/evidencias/a24/` |
| A25 | Simulacro de recuperación completa desde snapshot + `git clone` | `baseline-simulacro-a25` -> `site.yml` -> `regresion.yml` | `OK` (reconstrucción completa y `changed=0` en 2da corrida) | `docs/evidencias/a25/` |
| A26 | Documentación final, matriz, guion, tag y ensayo cronometrado | Verificación integral + tag Git | `OK` | `docs/evidencias/a26/` |
