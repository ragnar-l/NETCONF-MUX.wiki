# Ejemplo integrador - Modulo YANG (1)

Se presenta un ejemplo (modulo-plugin) integrando lo explicado anteriormente. Tiene como fin entender como se relaciona YANG con NETCONF y la relacion de SYSREPO con los plugins/aplicaciones.

El ejemplo que desarrollaremos es el de una alarma, en el cual el cliente NETCONF debera setear los parametros a la hora que desea que suene la misma, lo que vendria a ser **dato de configuracion**. 

Vamos a suponer que el dispositivo que hace de alarma extrae la hora desde una fuente externa que no es configurable. Este dato debera reflejarse en el modulo YANG como **dato de estado**.

Ademas, el modulo YANG define una **RPC** para poder activar o desactivar la alarma. Esto no quita que el usuario pueda setear o no una hora, simplemente definimos si queremos que la alarma este activa o no.

Por ultimo, el modulo YANG define una **notificacion** para avisar a los subscriptores NETCONF que la alarma se encuentra sonando.

## Modulo YANG - Alarma

En el [modulo YANG](https://github.com/ragnar-l/NETCONF-MUX/blob/master/moduloreloj/yang/alarma@2018-02-20.yang), podemos ver que el modulo tiene por nombre "alarmafulgor", seguidamente se asigna un prefijo para identificar al mismo junto con la descripcion de lo que hace y la fecha de revision. Es importante notar el **namespace** asignado al modulo.

    module alarmafulgor {
	    namespace "urn:ietf:params:xml:ns:yang:alarmafulgor";
	    prefix "rf-ar";
	    description
		    "Modulo alarma para ejemplo NETCONF";
	    
	    revision "2018-06-24" {
	    description
		    "Version 1.0.0";
	    }

Luego definimos tres tipos de datos, hora minuto y segundo. Esto se hace porque los datos de configuracion toman estos valores, los cuales tienen un rango definido con lo cual YANG brinda cierta consistencia.

	    typedef hora {
		    description "Las horas tendran un rango de valor de 0 a 23.";
		    type uint8 {
			    range "0..24";
		    }
		 }
    
	    typedef minuto { 
		    description "Los minutos tendran un rango de valor de 0 a 59. Este tipo definido se podria reutilizar para los segundos,pero a findes de hacerlo modular por si desea cambiarse se crea otro tipo especial para los segundos.";
		    type uint8 {
			    range "0..60";
		    }
	    }
	    
	    typedef segundo {
		    description "Rango de valores validos para los segundos.";
		    type uint8 {
			    range "0..60";
		    }
	    }

Se define un container para el almacen de **datos de configuracion**. Estos datos seran visibles tanto con la operacion **get** como **get-config**. Representan el momento en el que el cliente desea que suene la alarma. Ademas, se definde un ringtone con el fin de manipular datos tipo string, representando el sonido con el que sonara la alarma.

	    container alarma {
		    description "Contenedor de la configuracion del reloj";
	    
		    leaf horas {
			    description "Hora a la que se desea suene alarma.";
			    type hora;
		    }
    
		    leaf minutos {
			    description "Minuto en el que se desea que suene alarma.";
			    type minuto;
		    }
    
		    leaf segundos {
			    description "Segundo en el que se desea que suene alarma.";
			    type segundo;
		    }
    
		    leaf ringtone {
			    description "Ringtone con el que suena la alarma";
			    type string;
		    }
	    }

El siguiente container es utilizado para los **datos de estado**. Esto se indica con la sentencia **config false** en el container. Se indica asi que estos datos no son configurables por un cliente NETCONF sino que son brindados directamente por el dispositivo en cuestion. Unicamente podremos ver los valores del container con la operacion **get** (y no con get-config).

	    container reloj-sistema {
		    description "Representa a datos de estados del sistema la cual obtiene la hora del dispositivo.Estos datos no se encuentran en ningun datastore, puesto que no son configurables y como dijimos,representan datos de estado. Cuando la hora configurada en alarma llegue a ser igual a la del sistema,sonara una alarma.";
		    config false;
		    
		    leaf horasis {
			    description "Hora del dispositivo";
			    type hora;
		    }
		    
		    leaf minutosis {
			    description "Minuto del dispositivo";
			    type minuto;
		    }
		    leaf segundosis {
			    description "Segundo del dispositivo";
			    type segundo;
		    }
	    }

Definimos tambien una **RPC** llamada "alarmaconfig" con el fin de modelar la activacion o desactivacion de la alarma. La RPC tiene definida una entrada (comando) y una salida (respuesta) ambas de tipo string.

	    rpc alarmaconfig {
		    description "RPC que activa/desactiva la alarma segun el string enviado";
		    
		    input {
			    leaf comando {
				    type string;
			    }
		    }
		    
		    output {
			    leaf respuesta {
				    type string;
			    }
		    }
	    }

Por ultimo, definimos una notificacion que tiene un container de un solo nodo llamado **ringtone** (tipo string), para indicar una vez que suene la alarman cual es el ringtone que esta sonando. 

	    notification sonido {
		    container source {
			    leaf ringtone {
				    type string;
				    mandatory "true";
			    }
		    }
	    }
    }

> Nota: Como se puede observar, en YANG no se definen valores. Aqui
> unicamente se define una estructura de datos. Luego, los datos (enviados
> en formato **XML**) seran cargados a los correspondientes datastores
> respetando lo que dicte el modulo YANG.

Hasta aca queda definido totalmente el modulo que usaremos. En la siguiente seccion se instalara el modulo a SYSREPO y se definiran los valores iniciales que se cargaran al datastore startup.