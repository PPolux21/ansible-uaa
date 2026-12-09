# Rol `mariadb`

Instala y configura MariaDB en nodos Debian o Ubuntu. La dirección de escucha
por defecto es `localhost`; define `mariadb_bind_address` explícitamente si la
aplicación requiere conexiones desde otros nodos y limita el acceso con reglas de
red y autenticación apropiadas.

El rol usa la colección `community.mysql` y el paquete Python `python3-pymysql`.
Instala las colecciones del repositorio con:

```bash
ansible-galaxy collection install -r requirements.yml
```

## Variables principales

- `mariadb_packages`, `mariadb_service`: paquetes y nombre del servicio.
- `mariadb_bind_address`: interfaz/dirección de escucha.
- `mariadb_config_file`, `mariadb_socket`: rutas del sistema.
- `mariadb_remove_anonymous_users`, `mariadb_remove_test_database`: tareas de
  limpieza de seguridad; ambas están habilitadas por defecto y se pueden
  desactivar por grupo o nodo.

## Uso

```yaml
- hosts: db
  become: true
  roles:
    - role: mariadb
      tags: [db, mariadb]
```
