# Holded2Quipu

**Holded2Quipu** es una aplicación desarrollada en Python para facilitar la migración de facturas desde **Holded** a **Quipu**.
El proyecto nace de una necesidad real durante un proceso de migración entre ambas plataformas. Los archivos Excel exportados desde Holded no tienen la misma estructura que las plantillas de importación de Quipu, por lo que adaptar las facturas manualmente puede resultar lento, especialmente cuando hay un gran volumen de datos.

<p align="center">
  <img src="images/interfaz.png"
       alt="Interfaz gráfica de Holded2Quipu"
       width="700">
</p>

La aplicación automatiza este proceso y genera un nuevo archivo Excel preparado para ser importado en Quipu.

## Funcionalidades

- Conversión de facturas de venta de Holded a ingresos de Quipu.
- Conversión de facturas de compra de Holded a gastos de Quipu.
- Lectura opcional del archivo de contactos de Holded para recuperar los NIF.
- Las facturas se mantienen aunque el contacto no tenga NIF.
- Adaptación automática de diferentes formatos de fecha al formato requerido por Quipu.
- Introducción automática de un concepto cuando este campo está vacío.
- Interfaz gráfica para facilitar el uso de la aplicación.
- Generación de archivos Excel compatibles con las plantillas de importación de Quipu.

## Funcionamiento

El proceso de conversión es sencillo:

El usuario selecciona desde la aplicación el archivo Excel exportado de Holded y, opcionalmente, el archivo de contactos.
A continuación, Holded2Quipu procesa la información y genera un nuevo Excel preparado para su importación en Quipu.

<p align="center">
  <img src="images/funcionamiento.png"
       alt="Funcionamiento de Holded2Quipu"
       width="900">
</p>

## Ejecutable para Windows

La aplicación puede compilarse como un archivo .exe mediante PyInstaller. De esta forma, el usuario final puede utilizar Holded2Quipu en Windows sin necesidad de tener Python instalado.

## Compilación del ejecutable para Windows con PyInstaller

Para generar el ejecutable de Windows:

```bash
python -m PyInstaller --onefile --windowed --clean --name Holded2Quipu holded2quipu.py
```

Una vez finalizada la compilación, el ejecutable se encontrará en:

```text
dist/Holded2Quipu.exe
```

## Objetivo del proyecto

El objetivo principal ha sido automatizar una tarea que, realizada manualmente, requiere modificar y adaptar una gran cantidad de información entre dos formatos diferentes.
Con Holded2Quipu se reduce el trabajo manual y se simplifica el proceso de preparación de los archivos antes de importarlos en Quipu.

## Requisitos

Para ejecutar el código fuente:

- Python 3.10 o superior
- Tkinter

El programa no requiere librerías externas de Python.