# LOG

## Jueves, 2019-Oct-10

El usuario erchache2000 en [twitter](https://twitter.com/erchache2000/status/1181662702172868608) me habló del [CollpseOS](https://github.com/Obijuan/CollapseOS-FPGA). La idea de tener un sistema operativo super pequeño, en ensamblador, para el z80 me parece genial. Para temas docentes, es brutal. Lo voy a intentar poner en marchar en el Z80 del FPGA

Este es un primer roadmap. Todavía tengo mucho que aprender

- [x] Poner en marcha las herramientas de Collapse para sistemas modernos
- [ ] Ensamblar un programa hola mundo en el emulador. Comprobar que va
- [x] Generar el ejecutable del hola mundo con el zasm del Collapse y cargarlo en la FPGA
- [x] Convertir el hola mundo en una "app" de Collapse, usando sus constantes y su estructura
- [x] Implementnar la rutina PutC para enviar un carácter por el puerto serie
- [x] Enganchar ese PutC con las rutinas del sistema de collapse (stdio)
- [x] Hacer GetC (no bloqueante), sin buffer. Si hay carácter disponible se lee, si no se indica que NO hay
- [ ] Enganchar con la shell de colapse... ¡¡Probar!!
- [ ] Probar a cargar ficheros.bin externos, y ejecutarlos (ledp, etc...)
- [ ] Cabe el ensamblador? Meterlo!
- [ ] ¿Ensamblar un ledp desde collapse, cargarlo y ejecutarlo? Sería posible?

En la **carpeta tools** de collapse, se encuentran las herramientas para generar ejecutables desde un sistem operativo moderno (no desde dentro del propio collapse)

Dentro de tools/emu hay un Readme que te indica cómo compilar estas herramientas. He seguido los pasos y está todo OK

Ahora desde **tools/emul/shell** podemos arrancar la shell de colapse (que en realidad se está ejecutando en el emulador)

```
obijuan@Dagobah:~/develop/collapseos/tools/emul/shell$ ./shell 
Initializing filesystem
sh: 1: ../cfspack/cfspack: not found
Collapse OS
> peek 1
C3
> 
obijuan@Dagobah:~/develop/collapseos/tools/emul/shell$ 
```
Todavía no estoy familiarizado con los comandos, pero he visto que peek 1 es para volcar un byte, al que apunta el puntero actual de memoria (que creo que es 0 al inicio)

La ayuda de la shell se encuentra en **collapseos/doc/shell.md**

* El puntero de memoria (memptr) es de 16 bits y por defecto vale 0x0000. Se cambia de valor con el comando mptr y el valor hexadecimal de la nueva dirección. Al invocarlo imprime su valor, como confirmación de que ha funcionado ok

```
> mptr 42ff
42FF
>
```
* Peek permite visualizar la memoria, apuntada por mptr. Se le pasa como parámetro el número de bytes a leer

```
> mptr 0040
0040
> peek 2
5803
>
```

* Poke hace que todo lo recibido por la consola se guarde en la memoria

```
> mptr 5000
5000
> peek 10
00000000000000000000000000000000
> poke 5
> peek 5
68656C6C6F
>
```

Al introducir poke 5 se queda esperando hasta recibir los 5 bytes por la consola

* call: Llama a la rutina apuntada por memptr, y pone A y HL a los valores pasados como argumentos (por defecto a 0)

### Ensamblador

En la Alhambra II tenemos el sistema del Z80, con el puerto de los LEDs y la UART. El programa de prueba que tenemos es el que saca un valor por los LEDs:

```asm
;-- Sacar un valor por los leds

PORT_LEDS: equ 0x40  ;--Direccion del puerto de los LEDs
VALOR: equ 0xAA  ;-- Valor a sacar en los LEDs

    org 0x0000

    ;-- Cargar el valor en el registro A
    ld	A, VALOR

    ;-- Escribir el valor en puerto de los LEDs
  	out	(PORT_LEDS), A

    ;-- Terminar. El procesador se para
    halt
```

Lo ensamblamos con la **herramienta de GNU** para ver que funciona, y ver su **código máquina**:

```
$ z80asm -o leds-on.bin leds-on.s
$ hd leds-on.bin 
00000000  3e aa d3 40 76                                    |>..@v|
00000005
```
Lo **cargamos en el Z80** para comprobar que funciona bien:

```
$ ./z80-loader.py leds-on.bin 
Fichero a cargar: leds-on.bin
Tamano ROM: 16384
Tamano programa: 5
3E AA D3 40 76
Puerto serie: /dev/ttyUSB1
Cargando programa...
Enviando relleno...
Done!
```

### Ensamblador de Collapse

Ahora vamos a probar el ensamblador de Collapse, ejecutado en Linux. Vamos a ver si funciona primero

En el fichero collapse/doc/load-run-code.md vemos un ejemplo de cómo usar el ensamblador:

```
zasm < tosend.asm > tosend.bin
```
El ensamblador lo he compiado en el directorio .local/bin, que está en el path:

```
obijuan@Dagobah:~/develop/collapseos/tools/emul/zasm$ cp zasm $HOME/.local/bin
```
Voy a ensamblar el programa del leds-on.s pero la versión para collapse:

```
ld	A, 0xAA
out	(0x40), A
halt
```

Desde la consola ejecutamos:

```
obijuan@Dagobah:~/develop/CollapseOS-FPGA/test$ zasm < leds-on.s > leds-on.bin
obijuan@Dagobah:~/develop/CollapseOS-FPGA/test$ hd leds-on.bin 
00000000  3e aa d3 40 76                                    |>..@v|
00000005
```
¡Se ha ensamblado! ¡Y el binario es el mismo!!!!

El z80-loader.py lo tengo en el path, por lo que probamos a cargarlo:

```
obijuan@Dagobah:~/develop/CollapseOS-FPGA/test$ z80-loader.py leds-on.bin 
Fichero a cargar: leds-on.bin
Tamano ROM: 16384
Tamano programa: 5
3E AA D3 40 76
Puerto serie: /dev/ttyUSB1
Cargando programa...
Enviando relleno...
Done!
```

¡¡FUNCIONA!! He ensamblador el hola mundo con las herramientas de colapse y lo he cargado en hardware real!!!


### App Hola mundo de collapse

No es realmente una app de collapse, pero es el ejemplo del encendido de los LEDs siguiente la terminología de colapse:

```asm
;-- Vamos a dividir el soc FPGA en 8K ROM + 8K RAM
;-- ROM: 0000 - 1FFF
;-- RAM: 2000 - 3FFF
.equ	RAMSTART	0x2000
.equ	RAMEND		0x3FFF

;-- Puerto de los LEDs
.equ LEDS 0x40

  ;-- Arranca en la direccion 0
  jr init

;-- Interrupciones aqui... si las hubiese

  ;-- Inicializacion
init:

  ; Inicializar pila
  ld hl, RAMEND
  ld sp, hl

  ;-- Inicializacion de modulos

  jp mainLoop

  ;-- Carga de modulos


  ;-- Bucle principal
mainLoop:

    ;-- Sacar un valor por A
    ;-- Prueba de que la pila va bien
    ld A, 0xAA
    call showleds

    halt

;-- Mostrar por los LEDs el registro A
showleds:
    out (LEDS), A
    ret
```

Este programa se ensambla y se carga ok! :-)

## Jueves, 2019-Oct-11

Ya tengo funcionado stdioPutC y stdioGetC... pero al probar con la shell hay muchos problemas. ¡No funciona bien! Es parecido a lo que me pasaba en el z80 con intérprete de basic... ya estoy dudando de si es un fallo en el Z80 de icestudio...



TODO
