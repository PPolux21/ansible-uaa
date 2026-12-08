# Proyecto de Automatización y Administración de Servidores
### Redes y Telecomunicaciones — UAA (Laboratorio Ansible, Ubuntu Pro y Landscape)

## 1. Integrantes del Equipo
* **Estudiante 1:** Integración técnica, repositorio y nodo de control (`control-ansible`)
* **Estudiante 2:** Servidor Web Apache, rol base e idempotencia (`srv-web-01`)
* **Estudiante 3:** Base de Datos MariaDB, actualización e inventario técnico (`srv-db-01`, actualmente en espera)
* **Estudiante 4:** Coordinación, VM administrativa, Ubuntu Pro y Landscape (`srv-admin-01`)

## 2. Ficha Técnica del Nodo de Control (`control-ansible`)
* **Sistema Operativo:** Ubuntu 26.04.1 LTS (x86_64)
* **Versión de Ansible:** ansible [core 2.20.1]
* **Intérprete de Python:** /usr/bin/python3 (Python 3.14.4)
* **Versión de Git:** git version 2.53.0
* **Fecha de Configuración:** 2026-10-13

## 3. Estructura de Inventarios
* Laboratorio: `inventories/laboratorio/hosts.yml` (Conectividad sobre red privada Hamachi y soporte LAN)
* Producción: `inventories/produccion/hosts.yml` (Separado y protegido)

## 4. Guía de Reproducción Completa desde Cero (Disaster Recovery)
El laboratorio está diseñado para reconstruirse a partir de máquinas virtuales limpias con acceso base (SSH por llave, Python 3 y Hamachi) siguiendo esta secuencia:

1. **Restauración de Nodos:** Restaurar las máquinas virtuales activas (`control-ansible`, `srv-web-01`, `srv-admin-01`) al snapshot base limpio acordado (p. ej. `baseline-simulacro-a25`).
2. **Comprobación de Red Hamachi y Repositorio:** En `control-ansible`, verificar la red privada (`sudo hamachi list`) y clonar o actualizar el repositorio:
   ```bash
   git clone https://github.com/PPolux21/ansible-uaa.git ~/ansible-uaa
   cd ~/ansible-uaa
3. Comprobación de Enlace Ansible: Validar inventario y transporte SSH:
ansible-inventory --graph
ansible all -m ansible.builtin.ping --ask-become-pass
4. Despliegue Maestro Automatizado: Ejecutar playbooks/site.yml dos veces (sin Vault, usando únicamente --ask-become-pass; el grupo databases queda omitido automáticamente si srv-db-01 está en espera):
ansible-playbook playbooks/site.yml --syntax-check
ansible-playbook playbooks/site.yml --ask-become-pass
ansible-playbook playbooks/site.yml --ask-become-pass
5. Validación de Regresión: Confirmar que todos los componentes críticos reportan OK (failed=0, unreachable=0):
ansible-playbook playbooks/regresion.yml --ask-become-pass
