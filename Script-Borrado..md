Script borrado.

![image](https://github.com/xusepmir/ASIXJOSEP/assets/74268315/ee25db6c-9add-4cd1-aac8-7ea8aed9f60c)


```bash

#!/bin/bash

# Fer una còpia de seguretat de l'arxiu sudoers.

sudo mv /etc/sudoers /etc/sudoers.bak

# Desinstal·lar Apache2

sudo apt-get remove apache2

# Desinstal·lar slapd

sudo apt-get remove slapd

# Eliminar tots els fitxers al directori actual

sudo rm -rf ./*





