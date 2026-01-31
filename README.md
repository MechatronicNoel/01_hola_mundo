# Proyecto Hello World para STM32F4xx

Este es un proyecto básico de "Hello World" para la serie de microcontroladores STM32F4xx, diseñado como ejemplo introductorio para un tutorial en video sobre desarrollo STM32.

## Descripción

Este proyecto demuestra la configuración y operación fundamental de un microcontrolador STM32F4xx utilizando la biblioteca STM32Cube HAL (Hardware Abstraction Layer). Incluye:

- Configuración y control básico de GPIO
- Inicialización del reloj del sistema
- Configuración del manejo de interrupciones
- Un bucle principal simple que alterna un LED (equivalente a Hello World en sistemas embebidos)

El proyecto fue generado usando STM32CubeMX y puede ser compilado usando el makefile proporcionado.

## Requisitos

- Placa de desarrollo STM32F4xx (ej. STM32F401CCU6)
- STM32CubeIDE o cadena de herramientas compatible (GCC para ARM)
- Programador/depurador ST-Link o similar

## Estructura del Proyecto

- `Core/`: Archivos fuente y de cabecera de la aplicación
  - `Inc/`: Archivos de cabecera
  - `Src/`: Archivos fuente
- `Drivers/`: Controladores HAL de STM32 y CMSIS
- `Debug/`: Configuración de compilación y makefile
- `01_hola_mundo.ioc`: Archivo de proyecto STM32CubeMX

## Compilando el Proyecto

1. Asegúrate de tener instalada la cadena de herramientas ARM GCC
2. Abre un terminal en la raíz del proyecto
3. Ejecuta `make -C Debug` para compilar el proyecto
4. El binario se generará en el directorio `Debug/`

## Flasheando y Ejecutando

Usa tu programador preferido (ST-Link, J-Link, etc.) para flashear el archivo `.hex` o `.bin` generado a tu placa STM32.

## Tutorial en Video

Este proyecto acompaña a una serie de tutoriales en video sobre desarrollo STM32. Consulta el tutorial para obtener una guía paso a paso sobre cómo configurar tu entorno de desarrollo y entender el código.

## Licencia

Este proyecto es para fines educativos. Consulta las licencias de los controladores HAL de STM32 en el directorio `Drivers/`.