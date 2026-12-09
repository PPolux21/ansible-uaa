# Automatización de nodos con Ansible

Repositorio para organizar inventarios, playbooks y roles reutilizables de Ansible.
El proyecto está en proceso de desacoplamiento de una práctica académica; las
instrucciones para preparar inventarios locales y ejecutar validaciones se
completarán en la documentación del proyecto.

## Estructura actual

- `inventories/`: inventarios Ansible.
- `playbooks/`: playbooks de despliegue, actualización e inventario.
- `roles/`: perfiles reutilizables para configuración base, Apache y MariaDB.
- `templates/`: plantillas usadas por los playbooks.
- `logs/`: bitácoras y reportes generados localmente; los resultados no se
  versionan.

## Playbooks disponibles

- `playbooks/site.yml`: aplica la configuración base y los perfiles web, base de
  datos e inventario disponibles en `site.yml`.
- `playbooks/endurecer_ssh.yml`: endurece SSH como operación independiente; no
  forma parte de `site.yml`.
- `playbooks/actualizar_servidores.yml`: aplica actualizaciones del sistema.
- `playbooks/regresion.yml`: validaciones heredadas que se adaptarán para revisar
  cualquier inventario en una fase posterior.

Consulta [Solución de problemas](docs/PROBLEMAS_CONOCIDOS.md) si Ansible no
encuentra el inventario, SSH falla o un playbook presenta errores.
