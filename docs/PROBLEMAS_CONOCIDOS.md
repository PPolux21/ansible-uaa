# Solución de problemas

## Ansible no encuentra el inventario

Ejecuta los comandos desde la raíz del repositorio y confirma la ruta configurada
en `ansible.cfg`. Inspecciona los grupos y hosts con:

```bash
ansible-inventory --graph
ansible-inventory --list
```

## SSH rechaza la conexión

Comprueba que el nodo esté encendido, que la dirección y el puerto SSH sean
correctos, que la llave pública del usuario de Ansible esté instalada en el nodo
y que la llave privada local tenga permisos restrictivos. Verifica la huella del
nodo antes de aceptarla y conserva habilitada la comprobación de claves de host.

## Ansible no puede elevar privilegios

Confirma que el usuario remoto tenga permisos `sudo` y que el playbook configure
`become: true` cuando necesite privilegios administrativos. Si `ansible.cfg`
solicita contraseña de elevación, ejecútalo con `--ask-become-pass`.

## Error de sintaxis o YAML

Desde la raíz del proyecto, valida el playbook antes de ejecutarlo:

```bash
ansible-playbook playbooks/mi_playbook.yml --syntax-check
```

Revisa la indentación YAML, los nombres de módulos y que el inventario se pueda
interpretar correctamente.

## Una segunda ejecución sigue reportando cambios

Ejecuta el mismo playbook otra vez y revisa las tareas que vuelven a cambiar.
Prefiere módulos declarativos con un estado deseado (`state`) y evita comandos
que reporten cambios cuando no modificaron el sistema.
