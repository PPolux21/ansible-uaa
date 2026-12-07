# Procedimiento de Recuperación ante Bloqueo SSH o UFW
Si algún cambio de red, UFW o `sshd` impide el acceso remoto desde `control-ansible`:
1. **Ingresar por consola local del hipervisor (VirtualBox):**
   Abrir la ventana directa de la máquina afectada (`srv-admin-01` o `srv-web-01`) e iniciar sesión con el usuario `automatizacion`.
2. **Desactivar temporalmente el firewall UFW para diagnosticar:**
   ```bash
   sudo ufw disable
3. Revisar y, si es necesario, revertir el archivo de endurecimiento SSH:
sudo rm -f /etc/ssh/sshd_config.d/01-ansible-hardening.conf
sudo cp /var/backups/ssh_config/sshd_config.orig /etc/ssh/sshd_config
sudo /usr/sbin/sshd -t
sudo systemctl reload ssh
4. Verificar interfaz de red y Hamachi en el nodo:
ip -br a
sudo systemctl restart logmein-hamachi
sudo hamachi list
5. Revalidar conectividad desde control-ansible:
ssh -i ~/.ssh/ansible_uaa automatizacion@<IP_HAMACHI> "hostname"
ansible all --limit 'web:management' -m ansible.builtin.ping --ask-become-pass
