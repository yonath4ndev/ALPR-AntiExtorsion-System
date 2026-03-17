# 🚗 ALPR Anti-Extorsion System (Automatic License Plate Recognition)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-5C3EE8)
![Status](https://img.shields.io/badge/Status-MVP%20%2F%20PoC-success)

## 📌 Descripción del Proyecto
Este repositorio contiene la Prueba de Concepto (PoC) y el Producto Mínimo Viable (MVP) de un sistema de **Reconocimiento Automático de Placas Vehiculares (ALPR)**. 

Este módulo de Visión Computacional es el motor principal de un sistema integral de **prevención y acción inmediata contra la extorsión**. El objetivo es identificar en tiempo real vehículos sospechosos mediante la captura y digitalización de sus placas, permitiendo el cruce de datos con bases policiales o listas negras privadas.

*Nota: Este repositorio también sirve como entrega del Trabajo Final del curso de Deep Learning.*

## 🧠 Arquitectura Técnica (Deep Learning)
El pipeline de Visión Computacional está dividido en dos etapas fundamentales:

1. **Detección de Objetos (Object Detection - Placa):**
   - Utiliza redes neuronales convolucionales (CNN) para localizar la región de interés (ROI) donde se encuentra la placa vehicular dentro de un frame completo.
   - Aplica técnicas de *Bounding Box regression* para aislar la placa del resto del vehículo y del entorno, mitigando ruido visual.

2. **Reconocimiento Óptico de Caracteres (OCR):**
   - Una vez recortada la placa, se aplica un modelo de extracción de texto para convertir los píxeles de los caracteres en *strings* alfanuméricos procesables por bases de datos.
   - Contempla preprocesamiento de imágenes (escala de grises, binarización, umbralización) para mejorar el contraste antes de la inferencia del OCR.

## 📂 Estructura del Repositorio

```text
📁 ALPR-AntiExtorsion-System/
│
├── 📓 ALPR_Detection_and_OCR.ipynb   # Notebook principal con el código fuente de inferencia y entrenamiento.
├── 📁 data/                          # (Opcional) Carpeta para imágenes de prueba o validación.
└── 📄 README.md                      # Documentación técnica del proyecto.
