# Crear y ejecutar playbooks

Esta guía explica la estructura de un playbook y cómo dirigirlo a los nodos del
inventario. Los ejemplos no elevan privilegios ni cambian el estado de los nodos.

## 1. Crear un archivo desde la plantilla

Copia `playbooks/plantilla_playbook.yml` y usa un nombre descriptivo:

```bash
cp playbooks/plantilla_playbook.yml playbooks/consultar_servicio.yml
```

Antes de ejecutarlo, adapta las tareas, etiquetas y la ruta
`logs/mi_playbook/` al propósito de tu archivo. La plantilla deja el destino como
`all`, así que limita la ejecución al grupo o nodo que corresponda cuando pruebes
una tarea nueva.

## 2. Entender la estructura

Un playbook YAML empieza con `---`. Cada elemento de la lista principal es un
*play*, que combina un nombre, un destino y una lista de tareas:

```yaml
---
- name: Describir el objetivo
  hosts: "{{ target_hosts | default('all') }}"
  gather_facts: true
  become: false
  tasks:
    - name: Describir una tarea
      ansible.builtin.debug:
        msg: "Nodo={{ inventory_hostname }}"
      tags:
        - inspect
```

- `name` identifica el play y cada tarea en la salida de Ansible.
- `hosts` acepta un grupo, un host o un patrón del inventario. La expresión usa
  `target_hosts` si se entrega al ejecutar; de lo contrario selecciona `all`.
- `gather_facts: true` recopila datos del sistema antes de las tareas, disponibles
  en `ansible_facts`. Usa `false` si no los necesitas.
- `become: false` evita elevar privilegios. Actívalo con `true` solo cuando una
  tarea necesite permisos administrativos; Ansible puede solicitar la contraseña
  de `sudo` según la configuración.
- `tasks` se ejecuta en orden. Usa módulos con nombre completo, como
  `ansible.builtin.command`, `ansible.builtin.copy` o `ansible.builtin.debug`.

## 3. Seleccionar grupo o nodo

La plantilla acepta el destino como variable extra:

```bash
ansible-playbook playbooks/consultar_servicio.yml -e target_hosts=web
ansible-playbook playbooks/consultar_servicio.yml -e target_hosts=all
```

También puedes restringir el inventario con `--limit`. Se combina con `hosts` y
reduce la lista final:

```bash
ansible-playbook playbooks/consultar_servicio.yml -e target_hosts=web --limit web01
```

Revisa primero los grupos y hosts con `ansible-inventory --graph`.

## 4. Usar etiquetas

Asigna una o varias etiquetas a un play, rol o tarea bajo `tags:`. En la plantilla,
`inspect` selecciona la inspección y `report` selecciona la creación del reporte.
Usa `--tags` para elegir tareas etiquetadas:

```bash
ansible-playbook playbooks/consultar_servicio.yml --tags inspect
ansible-playbook playbooks/consultar_servicio.yml --tags report
```

Sin `--tags`, Ansible ejecuta todas las tareas del destino elegido. Antes de
seleccionar etiquetas, puedes inspeccionar el plan con `--list-tasks` o ver las
etiquetas con `--list-tags`.

## 5. Usar facts y privilegios con cuidado

Los facts son información recopilada del nodo, como distribución, versión y
hostname. La plantilla muestra cómo leerlos con valores de respaldo usando
`default(...)`. Para una consulta que no necesite esos datos, configura
`gather_facts: false` y evita el tiempo de recopilación.

`become` controla la elevación de privilegios. Las consultas de esta guía usan
`become: false`; para instalar paquetes o editar archivos del sistema, habilita
`become: true` en el play o en la tarea que lo necesita.

## 6. Guardar reportes locales

La plantilla delega las tareas de archivo a `localhost`, es decir, al equipo donde
se ejecuta Ansible. Usa una subcarpeta propia bajo `logs/`, por ejemplo
`logs/consultar_servicio/`. El directorio `logs/` está ignorado por Git y no se
versionan las bitácoras generadas.

## 7. Revisar antes de ejecutar

Desde la raíz del repositorio, valida sintaxis y revisa el conjunto de tareas:

```bash
ansible-playbook playbooks/consultar_servicio.yml --syntax-check
ansible-playbook playbooks/consultar_servicio.yml --list-tasks
ansible-playbook playbooks/consultar_servicio.yml --list-tags
```

## Playbooks breves de diagnóstico

Los siguientes ejemplos apuntan por defecto a `all`, no recopilan facts y no usan
`become`. Puedes seleccionar un grupo o host con `-e target_hosts=web` o
`--limit web01`.

| Archivo | Qué consulta | Etiquetas |
|---|---|---|
| `playbooks/diagnostico_ping.yml` | Comprueba que Ansible puede comunicarse con el nodo. | `connectivity`, `ping` |
| `playbooks/usuario_actual.yml` | Muestra qué usuario remoto ejecuta los comandos. | `identity`, `whoami` |
| `playbooks/fecha_hora.yml` | Muestra fecha, hora y zona configuradas en el nodo. | `clock`, `date` |

Ejemplos de ejecución:

```bash
ansible-playbook playbooks/diagnostico_ping.yml -e target_hosts=web
ansible-playbook playbooks/usuario_actual.yml --limit web01
ansible-playbook playbooks/fecha_hora.yml -e target_hosts=all
```

## Perfiles del proyecto

`site.yml` orquesta la configuración base, los perfiles `web` y `db`, y la
recopilación del inventario. Sus etiquetas principales son `base`, `web`, `db` e
`inventory`. El endurecimiento SSH se ejecuta por separado:

```bash
ansible-playbook playbooks/endurecer_ssh.yml
```

`regresion.yml` comprueba conexión Ansible, facts y espacio de disco para el
inventario o grupo seleccionado:

```bash
ansible-playbook playbooks/regresion.yml -e target_hosts=web
ansible-playbook playbooks/regresion.yml --limit web01
```
