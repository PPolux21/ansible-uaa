# Crear y ejecutar playbooks

Esta guía acompaña desde la clonación y preparación del inventario hasta la revisión del
resultado. Trabaja desde la raíz del repositorio y usa conectividad SSH directa
entre el nodo de control y los nodos administrados.

Clona el proyecto y entra al directorio:

```bash
git clone https://github.com/PPolux21/ansible-uaa.git
cd ansible-uaa
```

## 1. Preparar y clasificar los nodos

Copia el ejemplo a un archivo local, ignorado por Git:

```bash
cp inventories/hosts.example.yml inventories/hosts.local.yml
```

En `inventories/hosts.local.yml`, registra cada nodo bajo el grupo funcional que
corresponda. Define `ansible_host` para la dirección SSH y `ansible_user` y
`ansible_ssh_private_key_file` en el grupo o en cada nodo:

```yaml
all:
  children:
    servidores:
      vars:
        ansible_user: usuario_ansible
        ansible_ssh_private_key_file: ~/.ssh/id_ed25519
      children:
        admin:
          hosts:
            admin01:
              ansible_host: admin01.example.invalid
        web:
          hosts:
            web01:
              ansible_host: web01.example.invalid
        db:
          hosts: {}
```

Los nombres `.example.invalid` son marcadores; reemplázalos por nombres DNS o
IPs de tu red. Para un solo nodo, deja solo su grupo y entrada. Para 30 o más,
repite las entradas por función; no hay un límite estructural de hosts. Puedes
agregar variables a un host concreto cuando tenga otro usuario o llave.

Un grupo sin hosts es válido. `ansible-inventory --graph` lo muestra vacío y los
plays dirigidos a ese grupo se omiten con `skipping: no hosts matched`. Por
Por ejemplo, si no tienes nodos `db`, `site.yml` sigue con los otros grupos y omite
el perfil MariaDB.

Inspecciona el resultado antes de ejecutar tareas:

```bash
ansible-inventory -i inventories/hosts.local.yml --graph
ansible-inventory -i inventories/hosts.local.yml --list
```

## 2. Entender cada bloque del playbook

Copia la plantilla para comenzar un playbook propio:

```bash
cp playbooks/plantilla_playbook.yml playbooks/consultar_servicio.yml
```

Un playbook comienza con `---`. Cada elemento de la lista principal describe un
play; `tasks` contiene las acciones en el orden de ejecución:

```yaml
---
- name: Consultar información de nodos
  hosts: "{{ target_hosts | default('all') }}"
  gather_facts: true
  become: false
  tasks:
    - name: Mostrar hostname
      ansible.builtin.debug:
        msg: "{{ ansible_facts.hostname | default(inventory_hostname) }}"
      tags:
        - inspect
```

1. **`name`**: describe el objetivo; Ansible lo muestra durante la ejecución.
2. **`hosts`**: selecciona un host, grupo o patrón del inventario. Aquí usa la
   variable extra `target_hosts`; si no se define, toma `all`.
3. **`gather_facts`**: con `true`, Ansible recopila sistema operativo, hostname y
   otros datos en `ansible_facts`. Usa `false` para consultas que no los necesiten.
4. **`become`**: controla la elevación a `root`. Déjalo en `false` para inspección;
   actívalo en el play o tarea que administre paquetes o archivos protegidos.
   La configuración del proyecto deja la elevación global desactivada para que
   las consultas no pidan `sudo` por accidente.
5. **`tasks`**: lista ordenada de módulos. Usa nombres completos como
   `ansible.builtin.command`, `ansible.builtin.copy` y `ansible.builtin.debug`.
6. **`tags`**: etiqueta un play, rol o tarea para seleccionar esa parte más tarde.

## 3. Seleccionar hosts y grupos

Puedes pasar `target_hosts` al ejecutar la plantilla o un playbook que use esa
variable:

```bash
ansible-playbook playbooks/consultar_servicio.yml -i inventories/hosts.local.yml -e target_hosts=admin
ansible-playbook playbooks/consultar_servicio.yml -i inventories/hosts.local.yml -e target_hosts=all
```

`--limit` reduce todavía más el conjunto ya seleccionado por `hosts`:

```bash
ansible-playbook playbooks/consultar_servicio.yml -i inventories/hosts.local.yml -e target_hosts=web --limit web01
```

En este ejemplo, `target_hosts=web` selecciona el grupo y `--limit web01` deja
solo ese nodo. Los playbooks simples de diagnóstico aceptan `target_hosts` y
seleccionan `all` si no lo pasas.

## 4. Ejecutar ejemplos de diagnóstico

Estos playbooks consultan el nodo remoto, no elevan privilegios y no cambian su
configuración:

| Playbook | Qué demuestra | Etiquetas |
|---|---|---|
| `diagnostico_ping.yml` | Conectividad del módulo Ansible `ping` por SSH. | `connectivity`, `ping` |
| `usuario_actual.yml` | Usuario efectivo de la conexión, mediante `whoami`. | `identity`, `whoami` |
| `fecha_hora.yml` | Reloj y zona horaria reportados por el nodo. | `clock`, `date` |

```bash
ansible-playbook playbooks/diagnostico_ping.yml -i inventories/hosts.local.yml -e target_hosts=admin
ansible-playbook playbooks/usuario_actual.yml -i inventories/hosts.local.yml --limit web01
ansible-playbook playbooks/fecha_hora.yml -i inventories/hosts.local.yml -e target_hosts=all
```

El módulo Ansible `ping` confirma que Ansible puede ejecutar una tarea en el host;
no es una solicitud ICMP del comando de red `ping`.

## 5. Usar etiquetas

Sin `--tags`, se ejecutan todas las tareas aplicables al destino. Para elegir una
etiqueta, usa `--tags`:

```bash
ansible-playbook playbooks/diagnostico_ping.yml -i inventories/hosts.local.yml --tags ping
ansible-playbook playbooks/site.yml -i inventories/hosts.local.yml --limit web --tags web
```

Revisa las tareas y etiquetas que Ansible reconoce antes de ejecutarlas:

```bash
ansible-playbook playbooks/site.yml -i inventories/hosts.local.yml --list-tasks
ansible-playbook playbooks/site.yml -i inventories/hosts.local.yml --list-tags
```

Las etiquetas de `site.yml` seleccionan perfiles como `base`, `web`, `db` e
`inventory`. `endurecer_ssh.yml` no es parte del flujo y se invoca por separado.

## 6. Revisar sintaxis y colecciones

Desde la raíz del proyecto, valida cada archivo antes de ejecutarlo. La
validación de sintaxis no necesita conexiones SSH:

```bash
ansible-playbook playbooks/consultar_servicio.yml -i inventories/hosts.local.yml --syntax-check
```

El rol MariaDB usa la colección `community.mysql`. Instala las colecciones
necesarias con:

```bash
ansible-galaxy collection install -r requirements.yml
```

Si el inventario no contiene hosts `db`, el play MariaDB se omite; los demás
playbooks y perfiles no requieren que se instale esa colección mientras no se
use ese rol.

## 7. Elevación de privilegios

Las tareas de paquetes y configuración del sistema suelen requerir `become: true`
y permisos `sudo` en el usuario SSH. Si Ansible pide contraseña de elevación,
usa `-K` o `--ask-become-pass`:

```bash
ansible-playbook playbooks/site.yml -i inventories/hosts.local.yml --ask-become-pass
```

La contraseña se introduce en el prompt interactivo. No la pongas en el
inventario, en la línea de comandos ni en archivos versionados. Los playbooks de
ping, usuario y hora usan `become: false` y no necesitan esta contraseña.

## 8. Comparar ejecuciones para idempotencia

Ejecuta el mismo playbook dos veces con el mismo inventario, variables, límite y
etiquetas. Compara `changed` en el recap y revisa qué tareas cambiaron:

```bash
ansible-playbook playbooks/site.yml -i inventories/hosts.local.yml --limit web --tags web --ask-become-pass
ansible-playbook playbooks/site.yml -i inventories/hosts.local.yml --limit web --tags web --ask-become-pass
```

La primera instalación puede cambiar paquetes o archivos. Una segunda ejecución
estable debería mostrar `changed=0` para esas tareas. Las consultas de diagnóstico
son de solo lectura y normalmente no reportan cambios.

## 9. Consultar resultados y bitácoras

Ansible guarda la bitácora general en `logs/ansible.log`. Los playbooks generan
reportes bajo subdirectorios como `logs/inventario/`, `logs/regresion/` y
`logs/actualizar_servidores/`. La plantilla enseña cómo delegar la escritura a
`localhost` y guardar archivos por host en `logs/<nombre-del-playbook>/`.

`logs/` está ignorado por Git. Las bitácoras sirven para la revisión local y no se
suben al repositorio.

## 10. Flujos ya preparados

- `site.yml`: configuración base, perfil `web`, perfil `db` si tiene hosts y
  reporte de inventario.
- `regresion.yml`: conectividad, facts y espacio disponible; admite
  `-e target_hosts=admin` o `--limit web01`.
- `endurecer_ssh.yml`: endurecimiento SSH independiente, con elevación de
  privilegios. No se importa desde `site.yml`.
