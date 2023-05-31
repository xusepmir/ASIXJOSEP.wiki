# Script per a actualitzar els repositoris i paquets
# --------------------------------------------------

```bash

#!/bin/bash
cn=$(grep '^cn=' config.txt | cut -d '=' -f 2-)
archivo=log.txt
current_date=$(date)
valor=0


sudo apt-get update

    if [ $? -eq 0 ]; then

sudo apt-get -y upgrade

    echo "-----------------------------------------------------" >> $archivo
    echo "Els repositoris han sigut actualizats per (CN=$dc1)($current_date)" >> $archivo
    echo "-----------------------------------------------------" >> $archivo
  
    Valor=0

     else
                
            
    echo "-----------------------------------------------------" >> $archivo
    echo "Els repositoris no s'han pogut actualitzar (CN=$dc1)($current_date)" >> $archivo
    echo "-----------------------------------------------------" >> $archivo

     Valor=1

fi

    if [ $valor -eq 0 ]; then
        echo "La comanda s'ha executat correctament."
    else
        echo "La comanda no s'ha executat amb èxit."
    fi



