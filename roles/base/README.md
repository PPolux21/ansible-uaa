# Rol `base`

Instala paquetes comunes y mantiene activo el servicio SSH en nodos Linux.
El usuario de Ansible debe poder conectarse por SSH antes de ejecutar el rol.

## Variables

- `base_packages`: paquetes para instalar. Por defecto, `openssh-server` y
  `ca-certificates`.
- `base_ssh_service`: nombre del servicio SSH; por defecto, `ssh`. En sistemas
  que lo llamen `sshd`, sobrescribe esta variable.

El módulo `package` delega la instalación al gestor de paquetes disponible, pero
los nombres de paquete pueden variar entre distribuciones.

## Uso

```yaml
- hosts: servidores
  become: true
  roles:
    - role: base
      tags: [base]
```
