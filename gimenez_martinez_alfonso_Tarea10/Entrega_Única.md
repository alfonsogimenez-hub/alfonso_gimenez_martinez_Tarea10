# Preparación de USB con Ventoy y poner en el las 3 ISOS

### Selección de ISOS


| Distribución   | Uso                | Requisito RAM | Tamaño ISO | Facilidad de uso |
| ----------------- | -------------------- | --------------- | ------------- | ------------------ |
| Bookworm        | Bajo consumo       | 300 MB        | 600 MB      | Muy Alta         |
| **Bodhi Linux** | Rendimiento visual | 512 MB - 1 GB | ~800 MB     | Media            |
| Antix Linux     | Prioriza velocidad | 128 MB        | 2GB         | Media            |

### Fuentes oficiales:

Bookworm: https://sourceforge.net/projects/pb-gh-releases/https://www.linuxliteos.com

Bodhi Linux: https://www.bodhilinux.com/

Puppy Linux: https://puppylinux-woof-ce.github.io/

### Justificaciones

Bookworm: Es la opción más equilibrada para mi equipo teniendo en cuenta los componentes con los que debo de trbajar, de todas formas no garantiza 100% que funcione por lo tanto he puesto las otras dos para asegurar que podamos tener un linux funcional para este equipo aunque sea el mas liviano.

Bodhi Linux: Consume menos recursos y visualmente se ve mejor y es más fácil de usar e interactivo con el usuario.

Antix Linux: Es la última opción, consume más que las demás pero igualnente es de las más livianas que hay.

Además, las que he elegido son de 32 bits ya que no estoy seguro de que los ordenadores del taller puedan soportar 64 bits y ninguna necesita internet para instarla en nuestro ordenador.

### Configuración de las tres ISOS

# Configuración máquina virtual

### Bookworm:

Arranque:

![](assets/20260409_001818_image.png)

Instalador:

![](assets/20260409_001933_image.png)

Resultado final:

![](assets/20260409_001943_image.png)

### Bodhi Linux:

Arranque:

![](assets/20260409_001554_image.png)

Instalador:

![](assets/20260409_001645_image.png)

Resultado final:

![](assets/20260409_001710_image.png)

### Antix Linux:

Arranque:

![](assets/20260409_002907_image.png)

Instalador:

![](assets/20260409_002932_image.png)

No me ha dado tiuempo a echar bien la captura de lo rapido que ha sido, pero como se puede comprobar se ha instalado.

Resultado final:

![](assets/20260409_002923_image.png)

### USB con Ventoy y las 3 ISOS que vamos a intentar instalar

![](assets/20260420_145915_image.png)


# Arrancar el HP Compaq dc 7800 desde el USB Ventoy

El usb qu ehemos usado esta formateado en exfat, tiene una tabla de partiones MBR y además todas las isos que vamos a usar son todas de 32 bits por si acaso nuestro ordenador no soportaba versiones de 64 bits, porque no parecía que fuera capaz de ello.

![](assets/20260421_185004_IMG_20260417_171431.jpg)

Primermente, seleccionamos que el orden de arranque sea la unidad usb donde tenemos el ventoy y posteriormente cuando lo quitemos será el propio disco duro del ordenador.

![](assets/20260421_185103_IMG_20260421_153514.jpg)

Una vez en el ventoy, seleccionamos la iso de antix linux que creemos que puede ser la más fiable de que funcione.

![](assets/20260421_185220_IMG_20260421_153555.jpg)

Lo booteamos en modonormal.

![](assets/20260421_185238_IMG_20260421_153608.jpg)

seleccionamos la versiona de la iso que queremos que en este caso, sería la que viene por defecto.

![](assets/20260421_185423_IMG_20260421_153655.jpg)

Una ves que estamos dentro con el sistema operativo ya booteado, proceemos a hacer la instalación del mismo en el disco duro.

![](assets/20260421_185452_IMG_20260421_153726.jpg)

Lo instalamos.

![](assets/20260421_185512_IMG_20260421_154218.jpg)

aquí, ya se habrían copiado los archivos de instalación y procedemos a poner el nombre de nuestro equipo.

![](assets/20260421_185554_IMG_20260421_154325.jpg)

Seleccionamos el idioma y la distribución de teclado que queremos, en este caso español.

![](assets/20260421_185626_IMG_20260421_154413.jpg)

Y configuramos el usuario administrador ocn su contraseña.

![](assets/20260421_185645_IMG_20260421_154527.jpg)

Configuramos para que se inicie atumáticamente nuestro sistema operativo una vez que finalize la configuración.

![](assets/20260421_185725_IMG_20260421_154702.jpg)

Configuramos la fecha y hora del sistema para que no nos de ningún tipo de problema.

![](assets/20260421_185758_IMG_20260421_154847.jpg)

Y finalmente ya lo tendría totalmente instaldo y configurado y funciona perfectamente, con una interfaz muy intuitiva y fácil de usar y además con mucha fluidez por lo uqe es liviano y viene bastante bien para este tipo de equipos.

## Linux Mint

![](assets/20260421_190028_IMG_20260421_155228.jpg)

Este tipo de linux no es muy liviano y para este tipo de ordenador exige bastante, por lo que va muy lento e incluso se ha quedado pillado y no nos permitía avanzar, por lo que lo descartamos como una opción viable para este tipo de ordenador.

## Linux Bodhi

![](assets/20260421_190242_IMG_20260421_155705.jpg)

Hemos probado también con la distribución de lInux Bodhi Linux que es una más liviana que linux mint y que tiene una interfaz intuitiva, va menos fluido y consume más recursos que antix linux, además, nos da un fallo con el kernel y con el chip tpm de la plca base, por lo cual lo descartamos como una opción viable como sistema operativo para ese ordenador.

## Puppy Linux

![](assets/20260421_190704_IMG_20260421_160002.jpg)

Booteamos puppy linux para poder instalarlo, de primera sparece más pesado y menos liviano que antix linux además de que la interfaz no es muy intuitiva, va más lento.

![](assets/20260421_190920_IMG_20260421_160453.jpg)

Ya lo tenemos instalado, como he dicho antes su interfaz es muy poco intuitiva y más pesado que los demás por lo que lo descatamos también como una opción viable.

## Conclusion Final

En mi opinión la mejor distribución es antix linuxl porque es mucho más liviana que la demás, por lo que va más fluida y admeás su interfaz es mucho más intuitiva que las demás. Por lo que he visto respecto a otras perosnas la mayoría usa antix linux en ordenadores como este, por lo que toco correcto.


# Documentar de forma completa todo el proceso

![](assets/20260421_191818_IMG_20260417_170033.jpg)

Este es el quipo que nos ha tocado a nuestro grupo que es el 1.

Incidencias:

No superaba el post y escuchmos los pitidos que daban eran 5 por lo tanto debía de ser el problema la memoria RAM. COmo había 4 módulos probamos a hacer pruebas individuales con cada uno y al final concluímos que solo funcionaban bien dos de 1 GB, pero como nos falló también una ranura de la placa base de la memoria RAM, solo pudimos ponerle 1 GB de RAM. Por lo demás no tuvimos más incidencias con el ordenador.

Tuvimos otro problema con el pen, porque no le hicimos particiones y tuvimos que particionarlo con MBR para asegurarnos de que funcionaba además de que lo formateamos con exfat.

### Resultado Final

Todo ha quedado instalado, ya que hemos podido instalar dos distribuciones distintas de Linux (antix Linux y puppy linux) hemos dejado instalado como resultdo final antix linux, ya que era la que mejor iba y con al interfaz más intuitiva posible.
