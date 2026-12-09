# Automatización de nodos con Ansible

Repositorio para organizar inventarios, playbooks y roles reutilizables de Ansible.
Asume conectividad SSH directa desde el equipo de control hasta los nodos, ya sea
por LAN, VLAN o una red local de VMs. No configura ni requiere una VPN.

## Estructura actual

- `inventories/hosts.yml`: inventario base vacío seleccionado por defecto.
- `inventories/hosts.example.yml`: ejemplo con grupos y variables de conexión.
- `playbooks/`: playbooks de despliegue, actualización e inventario.
- `roles/`: perfiles reutilizables para configuración base, Apache y MariaDB.
- `templates/`: plantillas usadas por los playbooks.
- `logs/`: bitácoras y reportes generados localmente; los resultados no se
  versionan.

## Preparar el inventario local

```bash
cp inventories/hosts.example.yml inventories/hosts.local.yml
```

Edita `inventories/hosts.local.yml` con las direcciones o nombres DNS de tus
nodos, el usuario SSH y la ruta a tu llave privada. El archivo local está
ignorado por Git. Úsalo en los comandos con `-i inventories/hosts.local.yml`.

Consulta los grupos antes de ejecutar playbooks:

```bash
ansible-inventory -i inventories/hosts.local.yml --graph
```

## Playbooks disponibles

- `playbooks/site.yml`: aplica la configuración base y los perfiles web, base de
  datos e inventario disponibles en `site.yml`.
- `playbooks/endurecer_ssh.yml`: endurece SSH como operación independiente; no
  forma parte de `site.yml`.
- `playbooks/actualizar_servidores.yml`: aplica actualizaciones del sistema.
- `playbooks/regresion.yml`: comprueba conectividad, facts y espacio disponible
  para los nodos seleccionados.
- `playbooks/plantilla_playbook.yml`: base para copiar y adaptar un playbook.

Las guías rápidas de grupos, etiquetas y plantilla están en
[`docs/PLAYBOOKS.md`](docs/PLAYBOOKS.md). Instala las colecciones necesarias
para el perfil MariaDB con `ansible-galaxy collection install -r requirements.yml`.

Consulta [Solución de problemas](docs/PROBLEMAS_CONOCIDOS.md) si Ansible no
encuentra el inventario, SSH falla o un playbook presenta errores.
