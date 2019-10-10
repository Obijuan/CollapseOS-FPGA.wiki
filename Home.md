# LOG

## Jueves, 2019-Oct-10

El usuario erchache2000 en [twitter](https://twitter.com/erchache2000/status/1181662702172868608) me habló del [CollpseOS](https://github.com/Obijuan/CollapseOS-FPGA). La idea de tener un sistema operativo super pequeño, en ensamblador, para el z80 me parece genial. Para temas docentes, es brutal. Lo voy a intentar poner en marchar en el Z80 del FPGA

Este es un primer roadmap. Todavía tengo mucho que aprender

- [ ] Poner en marcha las herramientas de Collapse para sistemas modernos
- [ ] Ensamblar un programa hola mundo en el emulador. Comprobar que va
- [ ] Generar el ejecutable del hola mundo con el zasm del Collapse y cargarlo en la FPGA
- [ ] Convertir el hola mundo en una "app" de Collapse, usando sus constantes y su estructura
- [ ] Implementnar la rutina PutC para enviar un carácter por el puerto serie
- [ ] Enganchar ese utC con las rutinas del sistema de collapse (stdio)
- [ ] Hacer GetC (no bloqueante), sin buffer. Si hay carácter disponible se lee, si no se indica que NO hay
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



