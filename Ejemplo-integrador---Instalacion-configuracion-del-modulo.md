# Ejemplo integrador - Instalacion/configuracion del modulo

En la seccion anterior definimos nuestro modulo YANG. Ahora instalaremos el modulo a SYSREPO y cargaremos datos iniciales al datastore startup.

## Instalacion y manipulacion del modulo YANG a SYSREPO.

Antes de cargar los valores, debemos instalar el modulo. Haciendo uso de una terminal ingresamos con permisos de root:

    sudo sysrepoctl --install --yang=/moduloreloj/yang/alarma@2018-02-20.yang

> **Nota**: este paso se realiza una sola vez. No es necesario reinstalar el
> modulo, aun reiniciando el dispositivo.


Podemos verificar si el modulo se encuentra correctamente instalado ingresando:

    sudo sysrepoctl -l

Ademas, si en caso de error necesitamos borrar nuestro modulo instalado (con lo que se elimina tambien los valores que pueda tener asociado a algun datastore) podemos usar el comando:

    sudo sysrepoctl --uninstall --module=alarmafulgor

## Cargar valores iniciales al datastore startup.
Una vez instalado el modulo en SYSREPO, queda cargar los **datos de configuracion** inicial al startup. Para ello, usamos el archivo XML con la siguiente informacion:

    <alarma xmlns="urn:ietf:params:xml:ns:yang:alarmafulgor">
	    <horas>0</horas>
	    <minutos>0</minutos>
	    <segundos>0</segundos>
	    <ringtone>movistar por defecto</ringtone>
    </alarma>

Siendo breve, lo que se hace es cargar en el modulo **alarmafulgor** y en su container **"alarma"**, los datos indicados en el XML.

Para efectuar la carga de los datos a SYSREPO, ingresamos en una terminal el siguiente comando:

    sudo sysrepocfg --import=/moduloreloj/yang/alarmaconfig.xml --datastore=startup alarmafulgor


En este punto nos encontramos capaces de poder obtener los datos del datastore startup en SYSREPO para el modulo instalado.