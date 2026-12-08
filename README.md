# Twisted Metal 2 — Dark Tooth Mod (by Rek)

Modificación de ingeniería inversa para **Twisted Metal 2: World Tour (NTSC-U / `SCUS-943.06`)** sobre la base *Singletrac V3.6* de **[@inSAMity](https://www.youtube.com/@inSAMity)**.

Con **Dark Tooth**, `R2` dispara los conos de helado del personaje (proyectil tipo `0x3D`). **R8** parte del disco **R7 - Tema Dark Tooth** y convierte su selector de destino en una cámara que recorre la arena en 3D.

## Conos y cabeza jugable en R9

`R2` lanza los conos disponibles en una ráfaga en abanico con los modelos, colores y estelas de **R8 - Especial final**. La ráfaga usa un destello de salida y el ajuste de rumbo se aplica a cada proyectil. R9 reserva diez espacios para Dark Tooth, **8 para teledirigidos y 2 para normales**. Los normales salen por dos carriles elevados cerca del centro y avanzan en línea recta. Cada impacto o fin de vida libera espacio para otro cono del mismo tipo.

Si destruyen tu camión de Dark Tooth, sigues jugando como la cabeza con **110 puntos de vida** y su giro y balanceo originales. El **Especial** lanza esa misma cabeza hacia el blanco y la devuelve al jugador. La derrota se registra cuando destruyen también la cabeza. Al iniciar otra ronda, vuelves a jugar con el camión.

Tras eliminar a todos los enemigos, puedes usar el Especial contra el último carro derrotado antes de que termine la ronda. **R8 - Especial final** incluye ese disparo y la segunda fase jugable de la cabeza.

Abre el CUE de R9 en DuckStation con **8 MB de RAM** y arranca desde el disco. Ejecuta este comando desde la raíz del repositorio para construir R9 a partir del CUE de R8.

```powershell
python fuentes/tm2_r9.py "output/Singletrac V3.6 Mod by Rek R8 - Tema Dark Tooth/Singletrac V3.6 Mod by Rek R8 - Tema Dark Tooth.cue"
```

El BIN y el CUE se generan en `output/Singletrac V3.6 Mod by Rek R9 - Tema Dark Tooth/`.

Añade `--especial-r8` al mismo comando para generar el BIN y el CUE de **R8 - Especial final**.

## Teletransporte con cámara en R8

En una partida individual con Dark Tooth, pulsa **L3** para pausar el combate y abrir la cámara. Usa **W**, **A**, **S** y **D** para moverla. La mira indica el punto de llegada y se vuelve verde sobre suelo apto para Dark Tooth. **R1** recorre las alturas disponibles donde se superponen rutas. Pulsa **X** para ver la salida y la llegada a través del portal. **Círculo**, **L3** o **Start** cierran la cámara y vuelven al combate.

En DuckStation, abre el CUE de R8 con **8 MB de RAM** y el mando **DualShock** en modo analógico. Asigna **W/A/S/D** a **Arriba/Izquierda/Abajo/Derecha** de la cruceta, **X** a **Cruz** y una tecla a **L3**. En la configuración usada para desarrollar R8, esa tecla es **P**. Arranca desde el disco para cargar el código de R8. Puedes recuperar el progreso desde una tarjeta de memoria.

Para construir R8, usa Python y la cadena GNU `mipsel-none-elf`. Indica su carpeta `bin` con `--toolchain` si las herramientas están fuera de `PATH`.

```powershell
python fuentes/tm2_r8.py "output/Singletrac V3.6 Mod by Rek R7 - Tema Dark Tooth/Singletrac V3.6 Mod by Rek R7 - Tema Dark Tooth.cue" --toolchain "ruta/a/mips/bin"
```

La compilación genera el BIN y el CUE en `output/Singletrac V3.6 Mod by Rek R8 - Tema Dark Tooth/`.

## Teletransporte en R7

En una partida de un jugador con Dark Tooth, pulsa **L3** para pausar el combate y abrir el mapa de la arena. Mueve el cursor con la **cruceta**. Pulsa **R1** para alternar entre alturas donde se superponen rutas. Cuando el cursor indique **DESTINO LISTO**, pulsa **X** para saltar. **Círculo** vuelve al combate. El mapa admite destinos en torno a las rutas de la arena y comprueba el suelo alrededor del punto de llegada.

Abre el CUE de R7 en DuckStation con **8 MB de RAM** y un **DualShock** con el modo analógico activo y **L3** asignado. Arranca desde el disco para cargar el código de R7.

DuckStation puede iniciar esta edición en modo digital porque comparte el identificador del juego original. Desde la partida, pulsa **Esc** para abrir la pausa de DuckStation y selecciona **Alternar modo analógico**. Cuando el emulador confirme el cambio, vuelve al combate y pulsa la tecla asignada a **L3**.

Para generar el BIN/CUE de R7 usa Python y la cadena GNU `mipsel-none-elf`. El argumento `--toolchain` apunta a la carpeta `bin` de esa cadena y se puede omitir cuando está en `PATH`.

```powershell
python fuentes/tm2_r7.py "output/Singletrac V3.6 Mod by Rek R6 - Tema Dark Tooth/Singletrac V3.6 Mod by Rek R6 - Tema Dark Tooth.cue" --toolchain "ruta/a/mips/bin"
```

La compilación crea `output/Singletrac V3.6 Mod by Rek R7 - Tema Dark Tooth/`.

---

## Demostración de la versión anterior en YouTube

[![Ver demostración del mod en YouTube](https://img.youtube.com/vi/idx5JnMQbI4/hqdefault.jpg)](https://youtu.be/idx5JnMQbI4?si=klEMk667Yd6HLpYy)

*(Haz clic en la imagen para ver la demostración del mod en YouTube).*

## Características de los conos de R6 a R8

- **Ráfaga en abanico**. Una pulsación de `R2` llena los slots libres. La ráfaga completa lanza **12 Conos 2 guiados** y **4 Conos 1 estándar** en ángulos distintos.
- **Disparo sostenido y Rapid Fire**. Cada disparo individual lanza un Cono 2. Al mantener `R2` con el arreglo lleno, cada disparo libera el cono propio con menos tiempo de vida. Rapid Fire acelera esa cadencia.
- **Slots compartidos**. Las demás armas y los proyectiles de otros vehículos ocupan espacio en el mismo arreglo. Si los 16 slots están ocupados y Dark Tooth carece de conos propios, el siguiente disparo requiere un slot libre.
- **Conos**. La trayectoria sinusoidal conserva su fase inicial y la duración máxima es de unos 26 minutos. El modo con IA de jefe desactiva la órbita y selecciona al enemigo vivo más cercano cuando el cono sale sin blanco.
- **HUD**. El indicador `R2: CONES` muestra el botón de disparo.

---

## Fuentes

```text
├── DOCS_TECNICA.md        # Mapa de memoria y parches MIPS
├── build_portable.py     # Construcción de la edición anterior a R2
└── fuentes/
    ├── tm2_r6.py         # Parche R2 → R6 y generación del BIN/CUE
    ├── tm2asm.py         # Ensamblador MIPS
    └── tm2cd.py          # Utilidades de ISO 9660 y EDC/ECC
```

---

## Construcción de R6

Necesitas **Python 3.10+**, **Zopfli** y el par `.bin/.cue` de **Singletrac V3.6 Mod by Rek R2 - Tema Dark Tooth** en el mismo directorio. El script comprueba la identidad del ejecutable de R2 y localiza el BIN a partir del CUE.

Desde la raíz del repositorio, indica la ruta a tu CUE de R2.

```powershell
python -m pip install zopfli
python fuentes/tm2_r6.py "Mod_nuevo/Singletrac V3.6 Mod by Rek R2 - Tema Dark Tooth.cue"
```

El BIN y el CUE de R6 se generan en `output/Singletrac V3.6 Mod by Rek R6 - Tema Dark Tooth/`. `--salida` permite elegir otro directorio padre. Carga el CUE de R6 en DuckStation.

---


## Descarga Rápida (para los flojos)

- SI quieres descargar desde Drive aqui tienes la primera versión:  https://drive.google.com/file/d/1ngDeEmCstpgNxHT--vQ9xdypp3-v_glZ/view?usp=drive_link


## Configuración Recomendada en Emulador (DuckStation)

- **Memoria RAM:** Activar **8 MB de RAM** (requerido por el bloque descomprimido del mod base en `0x80640000`).
- **CPU Execution Mode:** *Recompiler* (funciona nativamente sin necesidad de *Interpreter*).
- **Partidas:** Iniciar partida limpia o cargar desde *Memory Card* (los *Save States* antiguos sobrescribirán la RAM con el código sin parches).

---

## Uso, Modificación y Créditos

- **Base original:** Este mod está construido sobre la base *Singletrac V3.6* de **[@inSAMity](https://www.youtube.com/@inSAMity)** y la imagen base de *Twisted Metal 2: World Tour (NTSC-U / `SCUS-943.06`)*.
- **Libertad para modificar:** Eres libre de estudiar, ajustar, experimentar o modificar el código, scripts y configuraciones para crear tus propias variantes o pruebas.
- **Condición obligatoria:** Se debe respetar y conservar la autoría y mención a **Rek** (`rek`) en las partes o rutinas desarrolladas por mí, sin borrar ni atribuirse mi trabajo como propio.

## Contacto y Comunidad

- **Email:** reksecsys@gmail.com
- **WhatsApp:** [@reksec]()
- [Canal Youtube](https://www.youtube.com/@rek-sec)

## Donaciones y Subscripciones

Si aprecias mi trabajo puedes donar o subscribirte en estos enlaces:

- **Donar:** [Realzia tu donación Aquí](https://2no.co/DonarModRek)
- ** Subscripciones:** [subscríbete](https://mpago.la/18qctze) 
---

*Desarrollado mediante análisis estático/dinámico en Ghidra y parcheo binario MIPS por **Rek**.*
