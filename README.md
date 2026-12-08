# Proyecto de Automatización y Administración de Servidores
### Redes y Telecomunicaciones — UAA (Laboratorio Ansible, Ubuntu Pro y Landscape)

## 1. Arquitectura, Topología e Integrantes
El laboratorio se opera actualmente sobre un entorno unificado en VirtualBox con **3 máquinas virtuales activas** conectadas mediante red privada **Hamachi** (`25.0.0.0/8`) y soporte en red LAN (`192.168.100.0/24`), mientras la VM de base de datos permanece en pausa (`En espera`):

```text
                       [ Red Privada Hamachi: 25.0.0.0/8 ]
                       [ Red LAN Puente: 192.168.100.0/24 ]
                                        |
              +-------------------------+-------------------------+
              |                                                   |
    [control-ansible]                                             |
    Hamachi: 25.36.166.245                                        |
    LAN:     192.168.100.168                                      |
    Rol:     Nodo de control (Ansible + Git)                      |
              |                                                   |
              +------ SSH (Ed25519 ~/.ssh/ansible_uaa) -----------+
              |                         |                         |
              v                         v                         v
        [srv-web-01]              [srv-admin-01]            [srv-db-01]
        Grupo: web                Grupo: management         Grupo: databases
        Hamachi: 25.32.150.213    Hamachi: 25.33.22.147     Estado: EN ESPERA
        LAN: 192.168.100.169      LAN: 192.168.100.167      (Grupo vacio hosts:{})
        Servicios:                Servicios:
         - Apache2 endurecido      - Ubuntu Pro (ESM/Land.)
         - SSH endurecido          - Landscape Client SaaS
                                   - SSH endurecido + UFW
```

### Ficha Técnica del Nodo de Control (`control-ansible`)
* **Sistema Operativo:** Ubuntu 26.04.1 LTS (x86_64)
* **Versión de Ansible:** `ansible [core 2.20.1]`
* **Intérprete de Python:** `/usr/bin/python3` (`Python 3.14.4`)
* **Versión de Git:** `git version 2.53.0`

## 2. Inventario y Seguridad Operativa
* **Inventario activo:** `inventories/laboratorio/hosts.yml`
  * `web`: `srv-web-01` (`IP_WEB` / default `25.32.150.213`)
  * `management`: `srv-admin-01` (`IP_ADMIN` / default `25.33.22.147`)
  * `databases`: declarado vacío (`hosts: {}`) con `srv-db-01` comentado en espera.
* **Configuración (`ansible.cfg`):** `host_key_checking = True`, `remote_user = automatizacion`, `private_key_file = ~/.ssh/ansible_uaa`, `become_ask_pass = True`.
* **Privilegios y secretos:** Las ejecuciones operativas utilizan únicamente `--ask-become-pass` (sin Vault requerido en flujo normal). Toda evidencia está sanitizada para omitir cuentas personales, tokens de Ubuntu Pro y llaves de Landscape.

## 3. Catálogo de Playbooks y Roles
| Playbook / Rol | Grupo destino | Propósito principal |
|---|---|---|
| `playbooks/site.yml` | Todos (maestro) | Punto de entrada único (rol base, SSH, Web, MariaDB omitido si vacío, Pro/Landscape seguro, inventario) |
| `playbooks/regresion.yml` | `all` + `localhost` | Suite automática de validación con resumen `OK`/`FAILED` por host |
| `playbooks/aplicar_base.yml` + `roles/base` | `all` | Paquetes esenciales (`openssh-server`, `dar`, `mutt`) y servicio `ssh` |
| `playbooks/endurecer_ssh.yml` | `web,management` | Respaldo `sshd_config.orig` + drop-in `01-ansible-hardening.conf` y validación `sshd -t` |
| `playbooks/deploy_web.yml` + `roles/apache` | `web` | Apache2, hardening HTTP (`99-ansible-hardening.conf`) y healthcheck HTTP 200 |
| `playbooks/deploy_mariadb.yml` + `roles/mariadb` | `databases` | Perfil MariaDB (omitido automáticamente mientras `databases` esté vacío) |
| `playbooks/ubuntu_pro.yml` | `management` | Consulta y reporte sanitizado de `pro status` y `pro security-status` (`attach` desactivado por defecto) |
| `playbooks/landscape.yml` | `management` | Verificación de `landscape-client`, logs sanitizados y reporte administrativo |
| `playbooks/inventario.yml` | `all` | Ficha técnica consolidada en `logs/inventario/` |
| `playbooks/actualizar_servidores.yml` | `all` | Actualización controlada `apt` con detección de reinicio y logs por host |

## 4. Procedimientos de Despliegue, Respaldo y Recuperación (Disaster Recovery)
1. **Respaldos implementados:**
   * **VirtualBox (en frío):** Snapshots `backup-a24-estable` y `baseline-simulacro-a25`.
   * **Configuraciones en nodos:** Respaldo inicial de SSH (`/var/backups/ssh_config/sshd_config.orig`) y de Apache (`/var/backups/apache2/apache2_pre_a19.tar.gz`).
   * *Nota:* El respaldo automático específico de MariaDB (A20/A23) queda en espera mientras no participe `srv-db-01`.
2. **Despliegue maestro completo desde `~/ansible-uaa`:**
   ```bash
   cd ~/ansible-uaa
   ansible-inventory --graph
   ansible all -m ansible.builtin.ping --ask-become-pass
   ansible-playbook playbooks/site.yml --syntax-check
   ansible-playbook playbooks/site.yml --ask-become-pass
   ansible-playbook playbooks/site.yml --ask-become-pass
   ```
   *(Para desplegar solo un perfil se pueden usar etiquetas: `--tags web`, `--tags management`, `--tags ssh`, `--tags inventario`).*
3. **Validación automática de regresión:**
   ```bash
   ansible-playbook playbooks/regresion.yml --ask-become-pass
   ```
4. **Recuperación desde cero (Simulacro A25 validado):**
   * Restaurar las 3 VMs activas al snapshot limpio (`baseline-simulacro-a25`), comprobar red Hamachi (`sudo hamachi list`), clonar el repositorio (`git clone https://github.com/PPolux21/ansible-uaa.git ~/ansible-uaa`), ejecutar `site.yml` dos veces (`changed=0` en la segunda corrida) y validar con `regresion.yml`.

## 5. Documentación Complementaria y Próximos Pasos
* Registro de fallas resueltas: `docs/problemas_conocidos.md`
* Matriz de pruebas final: `docs/evidencias/a26/01_matriz_pruebas_final.md`
* Guion y checklist de demostración: `docs/evidencias/a26/02_guion_y_checklist_demo.md`
* **Próximos pasos:**
  * Reactivar `srv-db-01` para completar las actividades en espera (A20 y parte MariaDB de A23).
  * Aplicar las actualizaciones pendientes reportadas en `srv-admin-01` mediante `playbooks/actualizar_servidores.yml`.
  * Utilizar la estructura modular de `playbooks/` y reportes ejecutivos como plantilla base para nuevos servicios de servidor.
