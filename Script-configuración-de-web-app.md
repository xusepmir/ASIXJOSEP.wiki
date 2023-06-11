# PART PHP
# ---------------------------------------------------------------------
<br>

<!doctype html>

<html lang="en">
  <head>
    <!-- Required meta tags -->
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <!-- Bootstrap CSS -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0-alpha1/dist/css/bootstrap.rtl.min.css" integrity="sha384-WJUUqfoMmnfkBLne5uxXj+na/c7sesSJ32gI7GfCk4zO4GthUKhSEGyvQ839BC51" crossorigin="anonymous">

    <title>Projecte Final Josep Espinós Barber (open ldap)</title>
  </head>

  <body class="p-3 mb-3 bg-info container">
    <div class="p-3 mb-3 bg-secondary">
      <div class="alert alert-secondary" role="alert">
        <p>Se encontra ara mateixa a la configuració, fer clic per a tornar a l'[Index](./index.html)!</p>
      </div>

      <br>
      <br>
      <br>
      <br>
      <br>
      <br>

      <div class="p-3 mb-3 bg-white text-black container text-center">
        <div>
          <h1>Valor Actual</h1>

          <br>
          <br>
          <br>
        </div>
      </div>
    </div>

   // <?php

    // Ejecutar el script actualitzar.sh utilizando shell_exec() 

    $output = shell_exec('sudo cat config.txt');

    // Mostrar la salida en una ventana emergente
    echo "<pre>$output</pre>";
    // ?>

    <br>
    <br>
    <br>

    <h1>Configura el seu administrador.</h1>
    <h2>Deus introduir el següent:</h2> 

    <br>
    <br>
    <br>

    ![Info](./config.png)

    <br>
    <br>
    <br>
    <br>
    <br>

    <style>
    .iframe-container {
        display: flex;
        justify-content: center;
        align-items: top;
        height: 100vh;
    }

    .iframe-container iframe {
        max-width: 100%;
        max-height: 100%;
    }
    </style>

    <div class="iframe-container">
      <iframe src="./config2.php" frameborder="4px"></iframe>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0-alpha1/dist/js/bootstrap.bundle.min.js" integrity="sha384-w76AqPfDkMBDXo30jS1Sgez6pr3x5MlQ1ZAGC+nuZB+EYdgRZgiwxhTBTkF7CXvN" crossorigin="anonymous"></script>
    </body>
  
    <footer>
      <br>
      <br>
      <div class="alert alert-secondary p-3 mb-3" role="alert">
        Contingut creat per Josep Espinós Barber.<p></p>
        [![Licencia de Creative Commons](https://i.creativecommons.org/l/by-sa/4.0/88x31.png)](http://creativecommons.org/licenses/by-sa/

# ---------------------------------------------------------------------
# PART PHP2
# ---------------------------------------------------------------------
<br>

<form method="POST" action="config2.php">
    <label for="cn">CN: </label>
    <input type="text" name="cn" id="cn" required>
    <br><br>
    
    <label for="dc">DC: </label>
    <input type="text" name="dc" id="dc" required>
    <br><br>
    
    <label for="dc2">DC2:</label>
    <input type="text" name="dc2" id="dc2" required>
    <br><br>

    <label for="dc3">Constrasenya:</label>
    <input type="text" name="dc3" id="dc3" required>
    <br><br>


    <br>

    
    <div class="justify-content: center;">

    <input type="submit" value="Introdueix">
    <br>

</div>
</form>

 //<?php
if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $cn = $_POST["cn"];
    $dc = $_POST["dc"];
    $dc2 = $_POST["dc2"];
    $dc3 = $_POST["dc3"];

    // Ejecutar el script externo pasando los valores como argumentos
    $output = shell_exec("sudo bash config.sh " . escapeshellarg($cn) . " " . escapeshellarg($dc) . " " . escapeshellarg($dc2) . " " .escapeshellarg($dc3));
    
    // Verificar si se produjo algún error en la ejecución del comando
    if ($output === null) {

        echo "Ocurrió un error al ejecutar el comando.";

    } else {

        echo "El comando se ejecutó correctamente.";
    }
}
 //?>

# PART EN BASH
# ---------------------------------------------------------------------
<br>

#!/bin/bash
current_date=$(date)

archivo="log.txt"

archivo2=config.txt

cn=$1
cd=$2
cd2=$3
cd3=$4

# Comprobar si el archivo existe
if [ -f "$archivo2" ]; then
  rm "$archivo2"
fi

# Crear el archivo nuevamente
echo "Creando el archivo $archivo2..."
touch "$archivo2"

echo "cn=$cn" >> config.txt
echo "dc1=$cd" >> config.txt
echo "dc2=$cd2" >> config.txt
echo "dc3=$cd3" >> config.txt

echo "----------------------------------------------------------------------------------------------------" >> $archivo
echo "S'han introduït valors d'administració.($current_date)("cn="$cn)" >> $archivo
echo "----------------------------------------------------------------------------------------------------" >> $archivo







