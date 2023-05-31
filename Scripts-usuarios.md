# Crear user amb grup

```bash 

#!/bin/bash

cn=$(grep '^cn=' config.txt | cut -d '=' -f 2-)
dc1=$(grep '^dc1=' config.txt | cut -d '=' -f 2-)
dc2=$(grep '^dc2=' config.txt | cut -d '=' -f 2-)
dc3=$(grep '^dc3=' config.txt | cut -d '=' -f 2-)


archivo=log.txt
current_date=$(date)

user=$1
ou=$2
password=$3
uid=$4
gid=$5




# Si el usuari existeix no el creará

   searchuid=$(ldapsearch -x -H ldap://localhost -b "dc=$dc1,dc=$dc2" -D "cn=$cn,dc=$dc1,dc=$dc2" -w "$dc3" "(uidNumber=$uid)" | grep uidNumber: | awk '{print $2}'| head -n 1)
        

        if [ "$(echo $searchuid)" = "$(echo $uid)" ]; then

            echo "L'usuari $user no se crearà degut a que el uid selecciona ja existeix"
            echo "-----------------------------------------------------" >> $archivo
            echo "L'usuari $user no se crearà degut a que el uid selecciona ja existeix ($current_date)(CN=$cn)" >> $archivo
            echo "-----------------------------------------------------" >> $archivo

            exit 1

        else 

            echo "$searchuid"
            echo "$uid"


                searchgid=$(ldapsearch -x -H ldap://localhost -b "dc=$dc1,dc=$dc2" -D "cn=$cn,dc=$dc1,dc=$dc2" -w "$dc3" "(gidNumber=$gid)" | grep gidNumber: | awk '{print $2}'| head -n 1) 
    

                    echo "$searchgid"
                    echo "$gid"

                        if [ "$(echo $searchgid)" = "$(echo $gid)" ]; then

                            
                                echo "L'usuari $user s'introduirà al grup $gid. "
                                echo "-----------------------------------------------------" >> $archivo
                                echo "L'usuari $user s'introduirà al grup $gid ($current_date)(CN=$cn)" >> $archivo
                                echo "-----------------------------------------------------" >> $archivo

                                echo "creant l'usuari $user espere ..."

                                touch $user.ldif

                                echo "dn: uid=$user,ou=$ou,dc=$dc1,dc=$dc2" >> $user.ldif
                                echo "objectClass: top" >> $user.ldif
                                echo "objectClass: inetOrgPerson" >> $user.ldif
                                echo "objectClass: posixAccount" >> $user.ldif
                                echo "objectClass: person" >> $user.ldif
                                echo "cn: $user" >> $user.ldif
                                echo "uid: $user" >> $user.ldif
                                echo "uidNumber: $uid" >> $user.ldif
                                echo "gidNumber: $gid" >> $user.ldif
                                echo "ou: $ou" >> $user.ldif
                                echo "homeDirectory: /home/$user" >> $user.ldif
                                echo "loginShell: /bin/bash " >> $user.ldif
                                echo "userPassword: $password ">> $user.ldif
                                echo "sn: $user" >> $user.ldif
                                echo "mail: $user@email.es" >> $user.ldif
                                echo "givenName: $user" >> $user.ldif



                                ldapadd -x -D "cn=$cn,dc=$dc1,dc=$dc2" -w "$dc3" -f $user.ldif

                                     if [ $? -eq 0 ]; then


                                            echo "L'usuari $user s'ha creat correctament"
                                            
                                            echo "-----------------------------------------------------" >> $archivo
                                            echo "L'usuari $user s'ha creat correctament ($current_date)(CN=$cn)" >> $archivo
                                            echo "-----------------------------------------------------" >> $archivo

                                            rm $user.ldif

                                            exit 0


                                    else

                                            echo "No ha sigut posible crear l'usuari $user"
                                            
                                            echo "-----------------------------------------------------" >> $archivo
                                            echo "L'usuari $user no s'ha creat correctament perquè ha fallat en la comanda LDAP ($current_date)(CN=$cn)" >> $archivo
                                            echo "-----------------------------------------------------" >> $archivo

                                            rm $user.ldif

                                            exit 1
                                    fi

                            else 

                                    echo "El grup $gid introduït no existeix. "

                                    echo "-----------------------------------------------------" >> $archivo
                                    echo "El grup $gid introduït no existeix ($current_date)(CN=$cn)" >> $archivo
                                    echo "-----------------------------------------------------" >> $archivo

                                    exit 2

               fi

                

            fi

```

# Crear user sense grup




















# Esborrar user