# Rol `apache`

Instala Apache, publica una página sencilla y valida una respuesta HTTP local.
La configuración de hardening activa cabeceras seguras y deshabilita módulos
opcionales. El rol usa rutas, servicio y utilidades de Apache propias de Debian y
Ubuntu; configura los valores por defecto en `defaults/main.yml` si tu sistema
usa otras rutas o nombres.

## Variables principales

- `apache_package_name`, `apache_service_name`: paquete y servicio.
- `apache_document_root`: raíz de documentos.
- `apache_site_label`: texto mostrado en la página.
- `apache_hardening_enabled`, `apache_healthcheck_enabled`: activan las tareas
  correspondientes.
- `apache_modules_to_enable`, `apache_modules_to_disable`: módulos gestionados.

## Uso

```yaml
- hosts: web
  become: true
  roles:
    - role: apache
      tags: [web, apache]
```
