
# NETCONF - Operaciones y Comunicacion

Para la comunicacion, NETCONF utiliza el paradigma de las **llamadas a procedimientos remotos** (RPC). Los clientes envian una RPC en formato XML (< rpc >) y los servidores responden con una RPC-Reply (< rpc-reply >) tambien en formato XML. Estos mensajes son transmitidos por a traves de una sesion segura orientada a la comunicacion (SSH, TLS, etc). Todos los mensajes, incluidos las operaciones como get, get-config, edit-config, etc. viajan a traves de RPC.

Al establecer la conexion, un primer mensaje **"hello"** es intercambiado entre el cliente y servidor NETCONF donde entre otras cosas se informa el id de la sesion, los '*capabilities*' soportados por el servidor, etc. Los capabilities son las funcionalidades que tiene implementada y soportada el servidor, a lo que el cliente debera ajustarse. El mensaje hello en el cliente no indica un id para la sesion, sino que esta es asignada por el servidor en su respuesta hello. A continuacion se deja un ejemplo de este mensaje.

    <hello xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
         <capabilities>
           <capability>
             urn:ietf:params:netconf:base:1.1
           </capability>
           <capability>
             urn:ietf:params:netconf:capability:startup:1.0
           </capability>
           <capability>
             http://example.net/router/2.3/myfeature
           </capability>
         </capabilities>
         <session-id>4</session-id>
       </hello>


## Operaciones
El protocolo NETCONF define un pequeño set de operaciones para administrar la configuracion de un dispositivo.  Las operaciones base son: 
  
  ## 1) < get >
 Devuelve la configuracion del DS running y los datos de estado. (Devuelve todo, tanto datos de estado como de configuracion).
 
 **Parametros**: 

 -  *Filter*:  Parametro que identifica la porcion de datos requerida.  Si no esta presente, la operacion devuelve toda la configuracion del datastore running y todos los datos de estado.
 
 ## 2) < get-config >
 Devuelve toda o parte de los datos de configuracion (unicamente, no devuelve datos de estado) de un datastore especificado. Notar que si hablamos de datastore, estamos hablando de datos de configuracion unicamente puesto que un dato de estado no se encuentra contenido por ningun datastore.
 
 **Parametros**: 

 - *Source*:  Nombre del datastore de configuracion requerido. Ejemplo running.
 -  *Filter*:  Parametro que identifica la porcion de dato de configuracion requerida.  Si no esta presente, la operacion devuelve toda la configuracion del datastore solicitado.

## 3) < edit-config >
Carga toda o parte de la configuracion enviada al datastore especificado (target DS).
     

**Parametros**:

-   *Target*: Nombre del datastore de configuracion a modificar. No puediendo ser startup, puede modificarse running o candidate.
-   *Default-operation*:  Selecciona la operacion a realizar. ( merge - replace - create - delete - remove - none).
- *Test-option*:  Parametro valido unicamente si el dispositivo notifica el soporte de :validate:1.1. 
	- Test-then-set: antes de aplicar la configuracion, verifica con < validate > que la sintaxis se encuentre correctamente escrita. Es la operacion por default para este parametro.
	- Set: Aplica la configuracion sin validar antes.
	- Test-only: Unicamente valida, sin setear la configuracion.
- Error-option: Unicamente puede ser:
	- Stop-on-error: Es la operacion por default. Aborta la operacion ante el primer error que encuentre.
	- Continue-on-error: Ante un error, continua el proceso de configuracion enviado. 
	- Rollback-on-error: Requiere la funcionalidad :rollback-on-error (**sysrepo no lo soporta aun**). Ante un error, revierte los cambios a la configuracion previa.


## 4) < copy-config >
Crea o reemplaza todo el contenido de un DS por el contenido de otra.
     
**Parametros**:

-   *Target*: DS destino a la cual se le cargaran los datos del DS fuente.
-   *Source*:  DS fuente.


## 5) < delete-config >
Borra la configuracion de un datastore. No se puede eliminar la configuracion del DS running.
     
**Parametros**:

-   *Target*: Datastore al cual se eliminan los datos de configuracion.

## 6)  < lock >
Permite al cliente bloquear enteramente un datastore para todas las sesiones. De esta forma se evita que multiples sesiones realicen cambios al mismo datastore, lo que podria ocasionar problemas.
     
**Parametros**:

-   *Target*: Datastore el cual se toma el lock.
- 
## 7)  < unlock >
Libera el lock tomado sobre un datastore por una sesion.
     
**Parametros**:

-   *Target*: Datastore del cual se libera el lock.


## 8)  < close-session >
Cierra la sesion actual del cliente NETCONF liberando previamente todos los locks tomados por el y los recursos asociados a la sesion.

## 8)  < kill-session >
Finaliza la sesion de un cliente NETCONF en particular. Libera todos los locks tomados por la sesion especificada.
     
**Parametros**:

-   *session-id*: Sesion que se quiere finalizar.


Fuente : https://tools.ietf.org/html/rfc6241#page-35