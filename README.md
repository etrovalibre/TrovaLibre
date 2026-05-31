# TrovaLibre

> 🇬🇧 English version: [docs/README.en.md](docs/README.en.md)

TrovaLibre es un reproductor de audio libre basado en Arduino, basado en TonUINO, pensado para que niñas y niños puedan escuchar cuentos, música y audio educativo mediante tarjetas RFID.

TrovaLibre es una adaptación y localización del proyecto de software libre TonUINO / TonUINO-TNG para usuarios castellanohablantes.

## Qué Es TrovaLibre

TrovaLibre mantiene la funcionalidad original de TonUINO-TNG y adapta su identidad y documentación para la comunidad de habla hispana.

## Origen y Créditos

- Proyecto original: TonUINO / TonUINO-TNG
- Se mantienen autores y créditos originales
- Se conserva la atribución a Thorsten Voss y Boerge1
- Se conserva la licencia GPL y los avisos legales

## Requisitos de Hardware

- Placa compatible con Arduino (Classic, Every, Every4808, ALLinONE, ALLinONE_Plus, variantes ESP32)
- Módulo DFPlayer Mini compatible
- Lector RFID MFRC522
- Botones (3, 5 o matriz 3x3 según configuración)
- Altavoz y, opcionalmente, detección de auriculares
- Opcional: NeoPixel ring, encoder rotatorio, potenciómetro, módulo BT

## Instalación

### Con PlatformIO

1. Instala PlatformIO.
2. Abre este repositorio.
3. Selecciona un entorno `TrovaLibre_*` en `platformio.ini`.
4. Compila y sube el firmware.

### Con Arduino IDE

1. Abre `TrovaLibre.ino`.
2. Selecciona placa y puerto.
3. Configura opciones de placa y funciones en `src/constants.hpp`.
4. Compila y sube.

## Configuración

- La configuración de placa y funciones está en `src/constants.hpp`.
- Los entornos de compilación están en `platformio.ini`.
- Los ajustes persistentes se guardan en EEPROM como en el proyecto original.

## Uso Básico

1. Enciende TrovaLibre.
2. Acerca una tarjeta RFID configurada.
3. Usa los botones para reproducir, pausar, cambiar pista y volumen.
4. Usa el menú admin para ajustes avanzados.

## Cómo Grabar Tarjetas RFID

1. Acerca una tarjeta nueva.
2. Sigue las locuciones.
3. Selecciona carpeta y modo.
4. Guarda la configuración de la tarjeta.

## Licencia

Este proyecto se distribuye bajo GNU GPL v3. Consulta `LICENSE`.

TrovaLibre está basado en el proyecto de software libre TonUINO / TonUINO-TNG.

## Contribuir

Consulta [`.github/CONTRIBUTING.md`](.github/CONTRIBUTING.md) para normas de contribución.
