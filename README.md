# Ansible para administrar nodos Linux

Repositorio con inventarios de ejemplo, playbooks y roles reutilizables. Se puede
clonar en una VM, servidor institucional o equipo físico que tenga Ansible y
conectividad SSH directa con sus nodos. El proyecto no crea ni requiere VPNs,
contenedores ni aislamiento de red.

## 1. Preparar el nodo de control

Clona el repositorio y trabaja desde su raíz:

```bash
git clone https://github.com/PPolux21/ansible-uaa.git
cd ansible-uaa
```

Instala Ansible y OpenSSH Client en el equipo desde el que administrarás los
nodos. Desde la raíz del repositorio, instala las colecciones declaradas por el
proyecto:

```bash
ansible-galaxy collection install -r requirements.yml
```

`community.mysql` se utiliza por el rol MariaDB. No se necesita para los
playbooks de diagnóstico, el perfil base, Apache o inventario.

## 2. Crear un inventario local

El inventario predeterminado `inventories/hosts.yml` está vacío. Crea una copia
local del ejemplo:

```bash
cp inventories/hosts.example.yml inventories/hosts.local.yml
```

Edita la copia con los nombres o IPs alcanzables de tu red, el usuario SSH y la
ruta a la llave privada. `hosts.local.yml` está ignorado por Git. No guardes
contraseñas ni llaves privadas en el inventario.

Clasifica los nodos por función, por ejemplo en `admin`, `web` y `db`. Un grupo
puede estar vacío: los playbooks dirigidos a ese grupo se omiten sin impedir que
se ejecuten los demás. Para administrar un nodo, conserva una entrada; para
30 o más, repite entradas bajo el grupo funcional apropiado.

Comprueba el inventario antes de ejecutar:

```bash
ansible-inventory -i inventories/hosts.local.yml --graph
ansible-inventory -i inventories/hosts.local.yml --list
```

## 3. Validar conexión y aprender la estructura

La sintaxis se puede validar sin conectar a los nodos:

```bash
ansible-playbook playbooks/diagnostico_ping.yml -i inventories/hosts.local.yml --syntax-check
```

Después, prueba la conexión y las consultas de solo lectura:

```bash
ansible-playbook playbooks/diagnostico_ping.yml -i inventories/hosts.local.yml
ansible-playbook playbooks/usuario_actual.yml -i inventories/hosts.local.yml
ansible-playbook playbooks/fecha_hora.yml -i inventories/hosts.local.yml
```

Usa [docs/PLAYBOOKS.md](docs/PLAYBOOKS.md) para crear un playbook desde
`playbooks/plantilla_playbook.yml`, elegir `hosts` o `target_hosts`, limitar con
`--limit`, seleccionar `tags` y comparar ejecuciones para revisar idempotencia.

## 4. Ejecutar perfiles del proyecto

`site.yml` aplica la configuración base, el perfil `web`, el perfil `db` si el
grupo existe y la recopilación de inventario. Los grupos vacíos se omiten. Por
ejemplo, si no hay nodos `db`, no se ejecuta el perfil MariaDB.

```bash
ansible-playbook playbooks/site.yml -i inventories/hosts.local.yml --syntax-check
ansible-playbook playbooks/site.yml -i inventories/hosts.local.yml --ask-become-pass
```

También puedes seleccionar un grupo o una etiqueta:

```bash
ansible-playbook playbooks/site.yml -i inventories/hosts.local.yml --limit web --tags web
ansible-playbook playbooks/site.yml -i inventories/hosts.local.yml --tags base
```

La validación de salud es independiente y acepta `target_hosts` o `--limit`:

```bash
ansible-playbook playbooks/regresion.yml -i inventories/hosts.local.yml -e target_hosts=admin
ansible-playbook playbooks/regresion.yml -i inventories/hosts.local.yml --limit web
```

El endurecimiento SSH es deliberadamente independiente de `site.yml`:

```bash
ansible-playbook playbooks/endurecer_ssh.yml -i inventories/hosts.local.yml --ask-become-pass
```

## 5. Contraseñas, colecciones e idempotencia

Los playbooks que usan `become: true` necesitan que el usuario remoto pueda usar
`sudo`. Cuando el entorno solicita contraseña, pásala en el prompt interactivo
con `--ask-become-pass` o `-K`; no la escribas en el inventario, la línea de
comandos ni archivos versionados.

La configuración base no eleva privilegios automáticamente. Solo los plays que
declaran `become: true` usan `sudo`, y la contraseña se solicita cuando añades
`-K`/`--ask-become-pass`.

Para comprobar idempotencia, ejecuta dos veces el mismo playbook sobre el mismo
inventario y destino. Compara los resúmenes `changed` y las tareas que informan
cambios. Las consultas de diagnóstico normalmente muestran `changed=0`; una
primera instalación puede cambiar paquetes y configuración, mientras una
segunda ejecución estable debería dejar de reportar cambios de configuración.

## 6. Consultar bitácoras

Ansible guarda su bitácora general en `logs/ansible.log`. Los playbooks que crean
reportes los organizan en subdirectorios como `logs/inventario/`,
`logs/regresion/` y `logs/actualizar_servidores/`. `logs/` está ignorado por Git;
los reportes y salidas locales no se publican.

## Estructura

- `inventories/hosts.yml`: inventario base vacío.
- `inventories/hosts.example.yml`: ejemplo comentado para copiar localmente.
- `playbooks/`: ejemplos didácticos, validaciones y perfiles operativos.
- `roles/`: perfiles comunes para base, Apache y MariaDB.
- `templates/`: plantillas de reportes.
- `docs/PLAYBOOKS.md`: guía paso a paso para construir y ejecutar playbooks.
- `docs/PROBLEMAS_CONOCIDOS.md`: solución de problemas comunes.
