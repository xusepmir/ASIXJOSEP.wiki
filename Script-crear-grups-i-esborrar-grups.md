# Crear grup
# -----------------------------------

```bash
#!/bin/bash
cn=$(grep '^cn=' config.txt | cut -d '=' -f 2-)
dc1=$(grep '^dc1=' config.txt | cut -d '=' -f 2-)
dc2=$(grep '^dc2=' config.txt | cut -d '=' -f 2-)
dc3=$(grep '^dc3=' config.txt | cut -d '=' -f 2-)

archivo=log.txt
current_date=$(date)

group=$1
guid=$3
ou=$2

ldapsearch -x -H ldap://localhost -b "dc=$dc1,dc=$dc2" "(cn=$group)" | grep -q "^dn:"

        if [ $? -eq 0 ]; then

            echo "El grupo $group ja existeix per lo tant no se creará"
            echo "-----------------------------------------------------" >> $archivo
            echo "El grup $group no es crearà pel fet que ja existeix.($current_date)(CN=$cn)" >> $archivo
            echo "-----------------------------------------------------" >> $archivo

            exit 0

        else


            ldapsearch -x -H ldap://localhost -b "dc=$dc1,dc=$dc2" -D "cn=$cn,dc=$dc1,dc=$dc2" -w "$dc3" "(gidNumber=$guid)" | grep -q "^dn:"

                    if [ $? -eq 0 ]; then

                            echo "El GUID $guid ja existeix per tant el grup $group no es creara."

                            echo "-----------------------------------------------------" >> $archivo
                            echo "El GUID $guid ja existeix per tant el grup $group no es creara.($current_date)(CN=$cn)" >> $archivo
                            echo "-----------------------------------------------------" >> $archivo




                            exit 1


                    fi

                        touch $group.ldif

                        echo "dn: cn=$group,ou=$ou,dc=$dc1,dc=$dc2" >> $group.ldif
                        echo "objectClass: top" >> $group.ldif
                        echo "objectClass: posixGroup" >> $group.ldif
                        echo "gidNumber: $guid" >> $group.ldif
                        echo "cn: $group" >> $group.ldif

                        ldapadd -x -D "cn=$cn,dc=$dc1,dc=$dc2" -w "$dc3" -f $group.ldif


                            if [ $? -eq 0 ]; then

                                    slapcat | grep $group

                                    echo "El grup $group s'ha creat correctament"

                                    echo "-----------------------------------------------------" >> $archivo
                                    echo "El grup $group s'ha creat correctament.($current_date)(CN=$cn)" >> $archivo
                                    echo "-----------------------------------------------------" >> $archivo

                                    cat $group.ldif

                                    rm $group.ldif

                            else 

                                    rm $group.ldif

                                    echo "El grup $group no s'ha creat correctament"
                                
                                    echo "-----------------------------------------------------" >> $archivo
                                    echo "El grup $group no s'ha creat correctament.($current_date)(CN=$cn)" >> $archivo
                                    echo "-----------------------------------------------------" >> $archivo

            fi



fi


```bash

# Esborrar grup
# -----------------------------------
```bash
#!/bin/bash
cn=$(grep '^cn=' config.txt | cut -d '=' -f 2-)
dc1=$(grep '^dc1=' config.txt | cut -d '=' -f 2-)
dc2=$(grep '^dc2=' config.txt | cut -d '=' -f 2-)
dc3=$(grep '^dc3=' config.txt | cut -d '=' -f 2-)

archivo=log.txt
current_date=$(date)

group=$1
ou=$2

ldapsearch -x -H ldap://localhost -b "dc=$dc1,dc=$dc2" "(cn=$group)" | grep -q "^dn:"

if [ $? -eq 0 ]; then

  echo "El grupo $group esta disponible per a borrar."
  echo "-----------------------------------------------------" >> $archivo
  echo "El grup $group se ha borrat.($current_date)(CN=$dc1)" >> $archivo
  echo "-----------------------------------------------------" >> $archivo

  ldapdelete -x -D "cn=$cn,dc=$dc1,dc=$dc2" -w "$dc3" "cn=$group,ou=$ou,dc=$dc1,dc=$dc2" 

  echo "El grup $grupo s'ha esborrat correctament."
  

  else

  echo "El grup $group no s'ha pogut borrar ja siga perque no existeix o ja esta borrat"

  echo "-----------------------------------------------------" >> $archivo
  echo "El grup $group no s'ha pogut borrar ja siga perque no existeix o ja esta borrat.($current_date)(CN=$dc1)" >> $archivo
  echo "-----------------------------------------------------" >> $archivo


  fi

```bash


