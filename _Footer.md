
Aquest script realitza una còpia de seguretat de l'arxiu `sudoers` canviant-li el nom a `sudoers.bak` al directori `/etc`. Després, desinstal·la Apache2, Slapd i elimina tots els fitxers al directori actual.
Recorda que has d'executar l'script amb privilegis de superusuari per realitzar aquestes operacions.
(una vegada aquest script haja corregut es perdran tots els permisos per a l'aplicació.)

```shell
#!/bin/bash

# Fer una còpia de seguretat de l'arxiu sudoers
sudo mv /etc/sudoers /etc/sudoers.bak

# Desinstal·lar Apache2
sudo apt-get remove apache2

# Desinstal·lar Slapd
sudo apt-get remove slapd

# Eliminar tots els fitxers al directori actual
sudo rm -rf ./*

