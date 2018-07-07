# Compilacion y Cross Compilacion (ARM)

> Importante usar el compilador https://github.com/raspberrypi/tools/tree/master/arm-bcm2708/arm-rpi-4.9.3-linux-gnueabihf 

> Ademas, hay que instalar lib32z1.

## Cross Compile
Requiere un entorno donde no se haya instalado sysrepo con anterioridad o de lo contrario eliminar cualquier libreria relacionada a sysrepo. Para el ejemplo, partimos de un SO Linux limpio.

Creamos los siguientes directorios en /home/user

    $ mkdir ~/armutils
    $ mkdir ~/armapps

La primer carpeta (armutils) contendra aplicaciones en formato ARM que no son necesarias para la ejecucion de sysrepo pero si son de ayuda para compilar todas las librerias. La segunda carpeta (armapps) contiene las aplicaciones que deberan pasarse al dispositivo.

Ademas, debemos contar con el compilador y agregarlo al bash de la siguiente forma

    $ sudo nano ~/.bashrc  
    $ export PATH="$PATH:/home/path/to/arm-compiler/bin"  
    $ . ~/.bashrc

## LIBYANG


Lo primero es cross compilar el pcre, libreria que utiliza LIBYANG.

```
$ wget ftp://ftp.csx.cam.ac.uk/pub/software/programming/pcre/pcre-8.42.zip
$ cd pcre
$ mkdir build
$ cd build
$ CC=arm-linux-gnueabihf-gcc CXX=arm-linux-gnueabihf-g++ cmake -DCMAKE_INSTALL_PREFIX=~/armapps ..
$ make
$ make install
 ```   
Se le indica el compilador a usar (CC y CXX) y con el flag -DCMAKE_INSTALL_PREFIX indicamos el path donde se instalara la libreria.

Luego, hay que compilar libyang.

```
$ git clone https://github.com/CESNET/libyang.git
$ cd libyang; mkdir build; cd build
$ CC=arm-linux-gnueabihf-gcc CXX=arm-linux-gnueabihf-g++ cmake -DCMAKE_INSTALL_PREFIX=~/armapps ..
$ make
$ make install
```

## Protocol Buffers
Luego hay que compilar el protocol buffer de google, esta herramienta no va a parar a /armapps sino que lo hara a /armutils. Primero compilamos normalmente para x86, sin especificar ningun directorio en especial.

```
# apt-get install autoconf libtool
$ git clone https://github.com/google/protobuf.git
$ cd protobuf
$ ./autogen.sh
$ ./configure --disable-shared
$ make
$ sudo make install
$ sudo ldconfig
$ make distclean
```
 Esta herramienta requiere compilarla 2 veces, la primera para x86 y una segunda vez para la arquitectura deseada. Para ello, luego del make distclean realizamos:
 
 ```
$ ./configure --host=arm-linux-gnu CC=arm-linux-gnueabihf-gcc CXX=arm-linux-gnueabihf-g++ --with-protoc=/usr/local/bin/protoc --prefix=~/armutils   
$ make    
$ make install
```

> **NOTA:** Esta herramienta no es de utilidad para la ejecucion de sysrepo pero si para la compilacion de la herramienta protocol buffer-c. No se como especificar al protocol buffer C para que se compile usando el protocol buffer que se encuentra en la carpeta /armutils (El cual se encuentra compilado para arm). La solucion que encontre fue hacer un respaldo de lo que se encuentre en /usr/local y reemplazarlo por el contenido de /home/user/armutils, de la siguiente forma:
> 
> 
> $ sudo cp -R -f /usr/local/* /home/respaldo 
> $ sudo cp -R -f /home/user/armutils/* /usr/local/

 
## Protocol Buffer - C

Esta herramienta tendra como directorio destino de instalacion /armapps. Para compilar hacemos:
 ```
$ git clone https://github.com/protobuf-c/protobuf-c.git
$ cd protobuf-c
$ ./autogen.sh
$ ./configure --host=arm-linux-gnu CC=arm-linux-gnueabihf-gcc CXX=arm-linux-gnueabihf-g++ --prefix=~/armapps
$ make
$ make install
 ```

## Libredblack

```
$ git clone https://github.com/sysrepo/libredblack.git
$ cd libredblack
$ ./configure --host=arm-linux-gnu CC=arm-linux-gnueabihf-gcc CXX=arm-linux-gnueabihf-g++ --prefix=~/armapps
$ make
$ make install
```

> **NOTA**: con el flag  "--host=arm-linux-gnu" tira errores, la unica solucion que encontre fue cambiar ese flag por cualquier otra arquitectura (ARM, por ejemplo) y pudo compilar usando el mismo compilador. No se que inconvenientes tendra. El comando valido entonces resulta:
> 
> $ ./configure --host=arm CC=arm-linux-gnueabihf-gcc CXX=arm-linux-gnueabihf-g++ --prefix=~/armapps

## libev-4.24
```
$ cd libev-4.24
$ ./autogen.sh
$ ./configure --host=arm-linux-gnu CC=arm-linux-gnueabihf-gcc CXX=arm-linux-gnueabihf-g++ --prefix=~/armapps
$ make
$ make install
```

# Building sysrepo

Una vez compilado todas las herramientas anteriores, compilamos sysrepo.


```
$ mkdir nbuild
$ cd nbuild
$ CC=arm-linux-gnueabihf-gcc CXX=arm-linux-gnueabihf-g++ cmake -DCMAKE_BUILD_TYPE=Debug -DCMAKE_INSTALL_PREFIX:PATH=~/armapps ..
$ make
$ sudo make install
```

> **NOTA 1** Si tira algunos errores de compilacion, es porque hay que tocar el archivo CMakeList.txt. Reemplazar por este https://github.com/ragnar-l/NETCONF-MUX/blob/master/CMakeLists.txt


> **NOTA 2** Cuando traté de compilar las librerias desde los repos de git (o sea, con las versiones actualizadas de cada liberia) me tiraba errores, incluso en la compilacion normal. Conviene utilizar el repo que arme (https://github.com/ragnar-l/Fulgacion) y compilar las librerias desde ahi. Las librerias pueden encontrarse en el directorio Fulgacion/sysrepo/libsaux/.
