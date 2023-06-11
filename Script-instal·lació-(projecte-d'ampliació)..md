# Amb aquesta linea es mes que suficient per a instal.lar les tecnologies.
```shell
#!/bin/bash
```
sudo apt install slapd && sudo apt install apache2 -y
```
```shell


## Verificar si Apache2 està instal·lat

if dpkg -s apache2 &> /dev/null; then
    echo "Apache2 está instalado en el sistema."
else
    echo "Apache2 no está instalado en el sistema."
    sudo apt install apache2;
fi


## "Verificar si slapd està instal·lat"

if dpkg -s slapd &> /dev/null; then
    echo "slapd está instalado en el sistema."
else
    echo "slapd no está instalado en el sistema."
    sudo apt install slapd
fi

--------------------------------------------------------------------------------------------------------------------------------------------

ℹ️ :
>Aquest script no ho he pogut acabar per falta de temps i perquè existeixen variacions a l'hora d'instal·lar *slapd , perquè no ixen el mateix numere de >diapositives quan es reinstal·le perquè ja es ténia i s'havia esborrat , que quan s'instal·la per primera vegada, Per tant com el mecanisme per a>d >detectar si un binari ja ha sigut instal·lat i s'elimine resultaria en una tasca titànica o almenys desconec si hi ha una forma fàcil d'obtindre.:note:

--------------------------------------------------------------------------------------------------------------------------------------------


