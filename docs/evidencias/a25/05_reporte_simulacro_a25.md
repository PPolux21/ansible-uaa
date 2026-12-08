# Reporte de Simulacro de Recuperacion Completa — Actividad 25

- **Baseline / Snapshot utilizado:** `baseline-simulacro-a25` (respaldo previo: `backup-a24-estable`)
- **Repositorio remoto:** `https://github.com/PPolux21/ansible-uaa`
- **Tiempo total de recuperacion:** <!-- Ejemplo: 6 minutos 40 segundos (T0 -> T1) -->

## 1. Checklist de Recuperacion por VM
| Nodo | Grupo | Estado | Verificaciones confirmadas |
|---|---|---|---|
| `control-ansible` | Control | OK | Hamachi activo (`25.36.166.245`), repo clonado desde GitHub, Ansible operativo |
| `srv-web-01` | `web` | OK | SSH endurecido restaurado, `apache2` reinstalado desde cero, HTTP 200 + cabeceras A19 |
| `srv-admin-01` | `management` | OK | SSH endurecido restaurado, UFW activo, Ubuntu Pro y Landscape Client activos y sanitizados |
| `srv-db-01` | `databases` | En espera (N/A) | Grupo declarado vacio en inventario; simulacro MariaDB omitido por alcance actual sin BD |

## 2. Problemas Encontrados y Correcciones Aplicadas
1. **Ausencia de snapshots previos en `srv-admin-01` y `srv-web-01` tras migracion `.ova`:**
   - *Problema:* Las VMs importadas como `.ova` al equipo anfitrion unico no conservaban los snapshots `00-instalacion-limpia` / `01-base-ssh`.
   - *Correccion:* Se creo primero un respaldo completo (`backup-a24-estable`) en las 3 VMs y se establecio el punto base reproducible `baseline-simulacro-a25` sin paquetes Apache ni drop-in SSH endurecido.
2. **Ausencia de `srv-db-01` (`databases`):**
   - *Problema:* El servidor de base de datos esta pausado (`En espera` en Trello).
   - *Correccion:* `inventories/laboratorio/hosts.yml` declara `databases: hosts: {}` permitiendo que `site.yml` y `regresion.yml` omitan ese bloque limpiamente (`SKIPPED`) sin fallar.
3. **Documentacion inicial incompleta en `README.md`:**
   - *Problema:* La guia de *Disaster Recovery* en `README.md` estaba truncada en la linea 27 y no incluia `site.yml` ni `regresion.yml`.
   - *Correccion:* Se actualizo la Seccion 4 de `README.md` con el procedimiento vigente paso a paso sin Vault (`--ask-become-pass`).
