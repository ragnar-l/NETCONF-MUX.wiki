# NETCONF - YANG

NETCONF no define especificamente un lenguaje de modelado de datos, uno podria usar cualquiera que se ajustara a sus necesidades. Dicho esto, **YANG** es un lenguaje de modelado de datos que nace especificamente para el uso con NETCONF.  A su vez, YANG al igual que NETCONF permite hacer diferencia de aquellos datos que van a ser de configuracion (lectura y escritura) de los datos de estado (solo lectura).

 En resumen, en YANG se puede definir claramente datos de configuracion y estado, las llamadas remotas (RPC's) y las notificaciones. Es importante comentar que en el modulo YANG no se definen valores (mas alla de lo que podamos hacer con "default") sino que esto se hace a traves de XML, como se vera mas adelante.


## YANG - Modulos y submodulos

A continuacion se describe como es la estructura de YANG y los diferentes tipos de representaciones que existen.

### LEAF 
Contiene un dato simple como string o un integer. Tiene exactamente un unico valor y no tiene nodos hijos.

***Ejemplo YANG***

    leaf host-name {
               type string;
               description "Hostname for this system";
    }

### LEAF-LIST
Es una secuencia de nodos leaf que tiene exactamente un valor para cada leaf.

   ***Ejemplo YANG***

     leaf-list domain-search {
         type string;
         description "List of domain names to search";
     }

### Container
Es usado para agrupar nodos en 'subtree'. Un container solo puede tener nodos hijos (que puede ser otro container, por ejemplo). Un container no tiene un valor, son los nodos hijos los que tomaran valores.

   ***Ejemplo YANG***

    container system {
             container login {
                 leaf message {
                     type string;
                     description
                         "Message given at start of login session";
                 }
             }
         }


### List Nodes
Define una secuencia de entradas tipo lista. Cada entrada queda identificada de manera inequivoca con los valores del nodo "key". Una lista puede definir multiples "keys" y puede contener muchos nodos que pueden ser containers, leaf, leaf-list, etc.

   ***Ejemplo YANG***

     list user {
         key "name";
         leaf name {
             type string;
         }
         leaf full-name {
             type string;
         }
         leaf class {
             type string;
         }
     }

 

## YANG - Definiciones especificas para los datos

### State data
Podemos modelar datos de estado con la sentencia '**config**'. Un dato de estado es un dato que no se encuentra almacenado en ningun datastore puesto que no es un dato de configuracion y no puede ser escrito por el usuario. Mas bien, este dato es un dato de lectura brindado por el dispositivo. No podra manipularse este dato con < edit-config > y tampoco podra ser obtenido con < get-config >, unicamente puede ser leido con la operacion < get >.

         leaf observed-speed {
             type uint32;
             config false;
         }

### Otros tipos de datos

Podemos definir nuestro propio tipo de dato (para por ejemplo, definir un rango de valores) con la sentencia **typedef**.

    typedef percent {
             type uint8 {
                 range "0 .. 100";
             }
             description "Percentage";
         }
    
         leaf completed {
             type percent;
         }

Ademas, YANG define los siguientes tipos de datos:

           +---------------------+-------------------------------------+
           | Name                | Description                         |
           +---------------------+-------------------------------------+
           | binary              | Any binary data                     |
           | bits                | A set of bits or flags              |
           | boolean             | "true" or "false"                   |
           | decimal64           | 64-bit signed decimal number        |
           | empty               | A leaf that does not have any value |
           | enumeration         | Enumerated strings                  |
           | identityref         | A reference to an abstract identity |
           | instance-identifier | References a data tree node         |
           | int8                | 8-bit signed integer                |
           | int16               | 16-bit signed integer               |
           | int32               | 32-bit signed integer               |
           | int64               | 64-bit signed integer               |
           | leafref             | A reference to a leaf instance      |
           | string              | Human-readable string               |
           | uint8               | 8-bit unsigned integer              |
           | uint16              | 16-bit unsigned integer             |
           | uint32              | 32-bit unsigned integer             |
           | uint64              | 64-bit unsigned integer             |
           | union               | Choice of member types              |
           +---------------------+-------------------------------------+


### RPCs
Todas las operaciones NETCONF son operaciones RPC (get, get-config, etc). YANG permite definir nuestra propia RPC indicando los datos de entrada y la respuesta a la misma.

     rpc activate-software-image {
         input {
             leaf image-name {
                 type string;
             }
         }
         output {
             leaf status {
                 type string;
             }
         }
     } 

Ejemplo de solicitud/respuesta de la operacion RPC definida en XML:

     <rpc message-id="101"
          xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
       <activate-software-image xmlns="http://acme.example.com/system">
         <image-name>acmefw-2.3</image-name>
      </activate-software-image>
     </rpc>

     <rpc-reply message-id="101"
                xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
       <status xmlns="http://acme.example.com/system">
         The image acmefw-2.3 is being installed.
       </status>
     </rpc-reply>

> **NOTA**: Para hacer uso de nuestras propias RPC, sysrepo y netopeer2
> definen la operacion user-rpc. No podremos interactuar con ellas sin
> esta operacion, mas adelante se explica esto.


### Notificaciones en YANG
YANG permite el modelado de las notificaciones en NETCONF.

    notification link-failure {
             description "A link failure has been detected";
             leaf if-name {
                 type leafref {
                     path "/interface/name";
                 }
             }
             leaf if-admin-status {
                 type admin-status;
             }
             leaf if-oper-status {
                 type oper-status;
             }
         }



Este es un breve resumen de como usar YANG, extraido de la [RFC 620](https://tools.ietf.org/html/rfc6020).