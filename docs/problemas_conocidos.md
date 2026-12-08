# Registro de Problemas Conocidos y Soluciones Técnicas Aplicadas

### 1. Congelamiento del Kernel Linux en VirtualBox 7.x (Intel 13ª Gen / Ubuntu)
* **Síntoma:** Al arrancar o restaurar un snapshot, la VM se congelaba en la rutina de instrucciones vectoriales (`raid6: avx2x2 gen()`).
* **Causa Raíz:** Incompatibilidad de temporizadores entre VirtualBox sobre Windows 11 con Hyper-V/NEM y snapshots tomados con la máquina encendida.
* **Solución:** Configurar paravirtualización **`KVM`**, controlador gráfico **`VMSVGA`** sin 3D, y tomar snapshots con las VMs apagadas (*en frío*).

### 2. Bloqueo o cambio de flujo respecto a Ansible Vault
* **Síntoma:** Error `Attempting to decrypt but no vault secrets found` cuando existían archivos cifrados requeridos en ejecución normal.
* **Solución vigente:** A partir de la Semana 4/5 el flujo operativo estándar utiliza únicamente `--ask-become-pass`. En `playbooks/ubuntu_pro.yml` (`site.yml`) la carga de Vault está condicionada a `ubuntu_pro_attach_enabled: false` para evitar fallos o ejecución accidental de secretos.

### 3. Fallo de Verificación de Huella SSH (`Host key verification failed`)
* **Síntoma:** SSH bloqueaba la conexión no interactiva al cambiar entre IP Hamachi y red local.
* **Solución:** Registrar huellas criptográficas con `ssh-keyscan -t ed25519 <IP> >> ~/.ssh/known_hosts` y mantener `host_key_checking = True`.

### 4. Advertencia de Inventario Vacío por Directorio de Ejecución
* **Síntoma:** `[WARNING]: No inventory was parsed, only implicit localhost is available` al ejecutar dentro de `playbooks/`.
* **Solución:** Ejecutar siempre los comandos desde la raíz del proyecto (`~/ansible-uaa`).

### 5. Interfaces de red inexistentes y demonio Hamachi tras migrar VMs como `.ova`
* **Síntoma:** Error `physical network interfaces were not found` (`wlx...`, `vboxnet0`) al importar `.ova` de Linux en Windows; además `srv-admin-01` quedaba en `status: logging in` sin ver la red en Hamachi y sin snapshots previos.
* **Solución:** Reasignar Adaptador 1 a tarjeta Wi-Fi en Puente y Adaptador 2 a `VirtualBox Host-Only Ethernet Adapter`, reiniciar `logmein-hamachi` para recuperar túneles directos, y generar nuevos snapshots en frío (`backup-a24-estable`, `baseline-simulacro-a25`).

### 6. Exclusión limpia de `srv-db-01` (`databases`) mientras permanece en espera
* **Síntoma:** Si un host apagado permanece activo en `hosts.yml`, las corridas globales fallan con `unreachable>0`.
* **Solución:** Declarar `databases: hosts: {}` comentando `srv-db-01` en `inventories/laboratorio/hosts.yml`, permitiendo que `site.yml` omita `deploy_mariadb.yml` (`skipping: no hosts matched`) y `regresion.yml` lo reporte como `SKIPPED`.
