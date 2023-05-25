sudo apt install slapd && sudo apt install apache2 -y
#!/bin/bash

Verificar si Apache2 está instalado
if dpkg -s apache2 &> /dev/null; then
    echo "Apache2 está instalado en el sistema."
else
    echo "Apache2 no está instalado en el sistema."
    sudo apt install apache2;
fi

Verificar si slapd está instalado
if dpkg -s slapd &> /dev/null; then
    echo "slapd está instalado en el sistema."
else
    echo "slapd no está instalado en el sistema."
    sudo apt install slapd
fi
