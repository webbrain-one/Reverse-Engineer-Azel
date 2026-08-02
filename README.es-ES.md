

<p align="center">
  <img src="https://i.imgur.com/1Wkha31.png">
</p>

# Ingeniería Inversa de Azel RPG
¿Por qué? 

Bueno, el artículo [La obra maestra perdida de Sega](https://www.theringer.com/2018/1/29/16940902/1998-video-games-panzer-dragoon-saga-missing-masterpiece) probablemente presenta un buen argumento.

Ghidra de la NSA (Arquitectura de Ingeniería Inversa Descompiladora Integrada Hexadecimal Genérica) agregó [soporte](https://github.com/NationalSecurityAgency/ghidra/pull/715) desde la v9.1 en adelante para el procesador SH-2, y yo tenía interés en convertirme en arqueólogo digital!


## Resumen del Proyecto

[Wiki/Discord](https://github.com/Aeonitis/Reverse-Engineer-Azel/wiki)

[Discusiones](https://github.com/Aeonitis/Reverse-Engineer-Azel/discussions)

- ¿Progreso del primer día? 
  - Desensamblado [MENUEN.PRG](https://github.com/Aeonitis/Reverse-Engineer-Azel/blob/main/AZEL_1/PRG/MENUEN.PRG.md)
- ¿Hallazgos interesantes/huevos de pascua en progreso? Ve a [Anomalías](https://github.com/Aeonitis/Reverse-Engineer-Azel/blob/main/Docs/ANOMALIES.MD)
- Análisis del disco: Información de archivos [@AZEL#I.MD](https://github.com/Aeonitis/Reverse-Engineer-Azel/blob/main/AZEL_1/AZEL%23I.md)
- Código en Assembly: [01000011](https://github.com/Aeonitis/Reverse-Engineer-Azel/blob/main/AZEL_1/0x00/_ASSEMBLY.md)
- Palabras y términos extraños encontrados [@Glosario](https://github.com/Aeonitis/Reverse-Engineer-Azel/blob/main/Docs/_Glossary.md)
- Mi viaje en ingeniería inversa [@Registros en solitario](https://github.com/Aeonitis/Reverse-Engineer-Azel/wiki/Logs-%5BSolo%5D)

## Estructura de directorios
```
├── AZEL_1             // Información específica del Disco 1.
│   ├── 01000011       // Código C para el Disco 1
│   ├── 0x00           // Código en Assembly para el Disco 1
│   ├── AZEL#I.md      // Análisis del Disco 1
│   ├── BIN            // Datos bajo tipos de archivo BIN
│   └── PRG            // Datos bajo tipos de archivo PRG
│
├── Abstract           // Datos no confirmados pero potencialmente útiles para verificaciones cruzadas futuras
│
├── Docs               // Documentación.
│   ├── ANOMALIES.md   // Descubrimientos inusuales encontrados y esperados en el futuro
│   ├── AUDIO.md       // Documentación de audio aquí
│   ├── GLOSSARY.md    // Documentación específica del dominio aquí
│   ├── MEMORY.md      // Documentación de memoria aquí
│   ├── VIDEO.md       // Documentación de video aquí
│   └── _SEGASATURN.md // Documentación específica de Sega Saturn
└── アゼル―パンツァードラグーン-RPG.MD  // Información general de Panzer Dragoon Swagger (PDS)
```

## Progreso

### PRGs

Nombre de archivo | Porcentaje | Descompilado (bytes) | Total (bytes)
---|------------|--------------------|---
1ST_READ.PRG | 74.70%     | 1,908              | 2,554
BTL_A3.PRG | 8.65%      | 3,256              | 37,660
BTL_A3_2.PRG | 8.39%      | 3,240              | 38,606
MENUEN.PRG | 54.39%     | 26,624             | 48,944
TWN_CAMP.PRG | 62.39%     | 18,655             | 29,899
WORLD.PRG | 21.66%     | 829                |3827

## ¿Quieres contribuir?
¡Bienvenido/a! Aquí está nuestro [Contributing.md](https://github.com/Aeonitis/Reverse-Engineer-Azel/blob/main/Docs/Rubric/Contributing.md)

Tengo un issue de discusión por archivo bajo la etiqueta [focus on file](https://github.com/Aeonitis/Reverse-Engineer-Azel/labels/focus%20on%20file) y ¡puedes comenzar con cualquier archivo que te guste!

¿Tienes alguna información genial de assembly? ¡No dudes en compartirla en la sección de [Issues](https://github.com/Aeonitis/Reverse-Engineer-Azel/issues) como un comentario :)


# Panzer Dragoon Saga
Panzer Dragoon Saga (PDS), también conocido como Azel: Panzer Dragoon RPG (アゼル ―パンツァードラグーンRPG―), ¡es un juego increíble!
- [The Appeal of Panzer](https://venturebeat.com/2012/01/11/the-appeal-of-panzer-dragoon-saga/)
- [Fan-Wiki](https://panzerdragoon.fandom.com/wiki/Panzer_Dragoon_Saga)

## Objetivos
- Comprender el hardware de Sega Saturn: Para realizar ingeniería inversa de un juego de Sega Saturn, es importante tener una comprensión sólida de la arquitectura de hardware de la consola. Esto incluye conocimiento del CPU, hardware gráfico, hardware de sonido y otros componentes del sistema. Tener una buena comprensión del hardware puede ayudarnos a identificar cómo el código del juego interactúa con el sistema y cómo implementa ciertas características.
- Comprender los formatos de archivo comunes de Saturn, recopilando documentación de Saturn.
- Buscar documentación sobre el proceso de arranque de Saturn
  - Saber qué archivo en la ISO es el binario principal que se ejecutará
  - Entender cómo el SH-1 del CD-ROM obtiene sus instrucciones (encontrar cuándo intenta leer un archivo específico). 
- Usar un depurador: Un depurador es una herramienta de software que nos permite avanzar paso a paso por el código del juego y analizar cómo se ejecuta. Esta puede ser una herramienta increíblemente útil para la ingeniería inversa de un juego, ya que nos permite ver cómo funciona el código en tiempo real e identificar funciones clave y estructuras de datos.
- Patrones y Estructuras: Al hacer ingeniería inversa de un juego, es importante buscar patrones y estructuras en el código y los datos. Esto incluye identificar bloques de código repetitivos, tablas de datos y otros patrones que pueden proporcionar información sobre cómo funciona el juego. Una vez que identifique estos patrones, podemos comenzar a mapear la lógica del juego y las estructuras de datos.
- Desensamblar: Desensamblar el código del juego implica convertir el código máquina compilado en lenguaje ensamblador. Este puede ser un proceso que consume mucho tiempo, pero puede proporcionar una comprensión más profunda de cómo funciona el código del juego y cómo interactúa con el hardware de Sega Saturn.
- Paciencia y Persistencia = ¡Aprender mientras se descubre más de un gran juego!


## Documentación:

### SH-2 (y otros subsistemas de Saturn)
- [SH-2 GCC C COMPILER](https://github.com/SaturnSDK/Saturn-SDK-GCC-SH2)
- [Renesas SH Instruction Set Summary](http://shared-ptr.com/sh_insns.html)
- [Renesas SH Instruction Set Project](https://github.com/shared-ptr/sh_insns)
- [Renesas SuperH disassembler](https://github.com/logic/sh2dis)
- [SuperH RISC Engine SH-2 Programming Manual [1996]](https://antime.kapsi.fi/sega/files/h12p0.pdf)
- [Sega Saturn Emulated Hardware](https://github.com/FCare/Kronos)
- [Game Modification Utilities](https://www.zophar.net/utilities/mod.html)
- [SH-2 CPU (Memory Map)](https://wiki.yabause.org/index.php5?title=SH-2CPU)

### Panzer Dragoon Saga
- [Panzer Dragoon Saga - The Cutting Room Floor](https://tcrf.net/Panzer_Dragoon_Saga)
- [RetroAchievements](https://retroachievements.org/game/14506)

### Emulación
- [uoYabause Blogs](http://www.uoyabause.org/blogs)
- [uoYabause Tutorial](https://fantasyanime.com/emuhelp/uoyabause)
- [YSS Loader](https://github.com/cyberwarriorx/yssloader)
- [Yabause Wiki](https://wiki.yabause.org)

### Herramientas para Saturn
- [Ghidra Releases](https://github.com/NationalSecurityAgency/ghidra/releases)
- [Ghidra Sega Saturn Loader](https://github.com/VGKintsugi/Ghidra-SegaSaturn-Loader)
- [Sega Master System/Game Gear Loader](https://github.com/VGKintsugi/Ghidra-SegaMasterSystem-Loader)
- [Jo-Engine (2D and 3D game engine)](https://github.com/johannes-fetz/joengine)
- [Save-Game Copier](https://github.com/slinga-homebrew/Save-Game-Copier)
- [Blender-to-Saturn-Model-Exporter](https://github.com/polygon-studio/Blender-to-Saturn-Model-Exporter)

### Ingeniería Inversa
- [Beginner Learning Materials on Reverse Engineering Video Games](https://github.com/kovidomi/game-reversing)
- [Decompilation Projects](https://www.resetera.com/threads/decompilation-projects-ot-free-next-gen-update-for-your-favorite-classics-a-link-to-the-past-pc-port-out-now.682687/#post-100662691)

### Archivo de Videojuegos
- [Mysterious origins of an uncrackable video game](https://www.bbc.com/future/article/20190919-the-maze-puzzle-hidden-within-an-early-video-game)
- [Game archiving faces challenges...](https://www.polygon.com/2013/3/30/4157594/game-archiving-faces-challenges-for-the-future-say-experts)
- [Archiving video games for humanities research](https://www.cambridge.org/core/journals/art-libraries-journal/article/abs/art-and-technology-archiving-video-games-for-humanities-research-in-university-libraries/5F8C480FC76784C83C3A80940ACE4EB0)

### Familia SuperH (no procesador SH-2)
- [SH2A [SH7211] Group Hardware Manual](https://www.renesas.com/us/en/document/mah/sh7211-group-hardware-manual)
- [SH3 [SH7706] Group Hardware Manual](https://www.renesas.com/us/en/document/mah/sh7706-group-hardware-manual)
