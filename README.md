# Gestión de Fotos con Reconocimiento Facial

Proyecto educativo en Python que utiliza **DeepFace** y **OpenCV** para detectar y reconocer rostros dentro de fotografías.

El programa compara las caras encontradas en distintas imágenes con un conjunto de personas conocidas y permite identificar cuáles coinciden con las referencias proporcionadas.

## Funcionalidades

* Carga imágenes de referencia desde la carpeta `conocidos/`.
* Detecta múltiples rostros dentro de cada fotografía.
* Compara cada rostro con las personas conocidas.
* Marca las coincidencias con un rectángulo verde y el nombre de la persona.
* Marca los rostros no reconocidos con un rectángulo rojo y la etiqueta `Desconocido`.
* Muestra cada fotografía procesada antes de continuar con la siguiente.
* Guarda las imágenes procesadas en la carpeta `resultados/`.
* Al finalizar, muestra un resumen con:

  * número total de fotografías analizadas;
  * número de personas conocidas distintas encontradas.

## Tecnologías utilizadas

* Python 3.12
* DeepFace
* OpenCV
* FaceNet

## Estructura del proyecto

```text
GestionFotos/
│
├── conocidos/
│   └── .gitkeep
│
├── pruebas/
│   └── .gitkeep
│
├── resultados/
│   └── .gitkeep
│
├── reconocer_amigos.py
├── requirements.txt
├── .gitignore
└── README.md
```

## Instalación

Se recomienda utilizar un entorno virtual.

Instala las dependencias con:

```bash
pip install -r requirements.txt
```

## Uso

### 1. Agregar personas conocidas

Coloca dentro de la carpeta `conocidos/` una fotografía individual de cada persona que quieras reconocer.

Las imágenes deben estar en formato PNG y el nombre del archivo será utilizado como nombre de la persona.

Por ejemplo:

```text
conocidos/
├── Ana.png
├── Carlos.png
└── Maria.png
```

### 2. Agregar fotografías para analizar

Coloca las fotografías que quieras procesar dentro de:

```text
pruebas/
```

Estas fotografías pueden contener una, varias o ninguna de las personas conocidas.

### 3. Ejecutar el programa

```bash
python reconocer_amigos.py
```

El programa mostrará cada fotografía procesada en una ventana.

Presiona una tecla para continuar con la siguiente imagen.

Las imágenes procesadas se guardarán en:

```text
resultados/
```

## Imágenes de ejemplo

Las imágenes utilizadas durante el desarrollo no están incluidas en este repositorio, ya que fueron proporcionadas como recursos educativos del curso.

Para probar el programa se deben utilizar imágenes propias o imágenes cuya licencia permita su uso.

## Sobre el proyecto

Este proyecto fue desarrollado como parte de un **curso de Python en Udemy** con fines de aprendizaje.

La implementación se realizó siguiendo los contenidos y ejercicios del curso y utilizando **herramientas de inteligencia artificial como apoyo durante el desarrollo**.

El objetivo del proyecto fue practicar el uso de bibliotecas externas, manipulación de imágenes con OpenCV y reconocimiento facial mediante DeepFace, y no implementar un sistema de reconocimiento facial desde cero.
