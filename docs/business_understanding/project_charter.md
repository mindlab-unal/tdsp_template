# Project Charter - Entendimiento del Negocio 

## Nombre del Proyecto

**Sistema de Diagn�stico Asistido para la Clasificaci�n de Tumores Cerebrales**

---

# Objetivo del Proyecto

El presente proyecto tiene como objetivo desarrollar un sistema de diagn�stico asistido basado en t�cnicas de _Deep Learning_ para la clasificaci�n autom�tica de tumores cerebrales a partir de im�genes m�dicas.

Para ello, se dispone de una base de datos compuesta por aproximadamente **7.200 im�genes cerebrales** categorizadas en cuatro clases:

- Glioma
- Meningioma
- Pituitary
- Sin tumor

El dataset se encuentra dividido en conjuntos de entrenamiento y prueba con una distribuci�n balanceada entre las clases, lo que permite entrenar y evaluar modelos de manera adecuada.

El prop�sito principal del proyecto no consiste �nicamente en realizar una clasificaci�n autom�tica del tipo de tumor presente en la imagen, sino tambi�n en desarrollar un modelo capaz de:

- Explicar la raz�n de sus predicciones.
- Indicar el nivel de confianza asociado a cada decisi�n.
- Identificar las regiones relevantes de la imagen que influyen en la clasificaci�n.

De esta manera, se busca construir una herramienta interpretable y confiable que pueda servir como apoyo en procesos de an�lisis cl�nico y diagn�stico m�dico asistido.

---

# Alcance del Proyecto

## Incluye

- Trabajo sobre una base de datos de 7.200 im�genes m�dicas etiquetadas.
- Procesamiento y an�lisis exploratorio de im�genes cerebrales.
- Desarrollo de un modelo de _Deep Learning_ para clasificaci�n multiclase.
- Integraci�n de mecanismos de atenci�n (_Attention Modules_) o arquitecturas basadas en _Vision Transformers (ViT)_.
- Aplicaci�n de t�cnicas de preprocesamiento y aumento de datos (_Data Augmentation_).
- Implementaci�n de m�todos de interpretabilidad para explicar las predicciones del modelo.
- Evaluaci�n estad�stica mediante m�tricas de desempe�o y validaci�n.

## Excluye

- Diagn�stico de enfermedades neurol�gicas distintas a las contempladas en el dataset.
- Identificaci�n de enfermedades cerebrovasculares, infecciones cerebrales o enfermedades neurodegenerativas.
- Uso cl�nico oficial sin validaci�n m�dica especializada.
- Integraci�n con sistemas hospitalarios reales o software m�dico comercial.

---

# Metodolog�a

El proyecto seguir� una metodolog�a basada en t�cnicas modernas de visi�n computacional y aprendizaje profundo aplicadas al an�lisis de im�genes m�dicas.

## Preprocesamiento de Im�genes

Se contempla aplicar t�cnicas como:

- Normalizaci�n de intensidad mediante **Z-Score**.
- Eliminaci�n de cr�neo (_Skull Stripping_), si las im�genes lo requieren.
- Redimensionamiento y estandarizaci�n de im�genes.
- Mejora de contraste y reducci�n de ruido.

## Data Augmentation

Con el fin de mejorar la capacidad de generalizaci�n del modelo, se aplicar�n t�cnicas espec�ficas para im�genes m�dicas:

- Rotaciones leves.
- Ajustes de brillo y contraste.
- Zoom moderado.
- Desplazamientos controlados.

## Modelamiento

En lugar de utilizar �nicamente arquitecturas CNN tradicionales como ResNet o VGG, se plantea implementar mecanismos de atenci�n (_Attention Modules_) o modelos basados en _Vision Transformers (ViT)_.

Este enfoque permitir� que el modelo:

- Ignore regiones de tejido sano.
- Se concentre en anomal�as morfol�gicas relevantes.
- Mejore la interpretabilidad de las predicciones.

Adem�s, se considera utilizar t�cnicas de _Transfer Learning_ con modelos preentrenados como:

- EfficientNetV2
- Swin Transformer

Posteriormente, se realizar� un proceso de _Fine-Tuning_ progresivo para optimizar el rendimiento sobre el dataset espec�fico.

## Interpretabilidad del Modelo

Con el objetivo de explicar las decisiones del sistema, se evaluar� la implementaci�n de t�cnicas como:

- Grad-CAM
- Attention Maps
- Visualizaci�n de regiones relevantes

Estas herramientas permitir�n identificar qu� zonas de la imagen influyen directamente en la predicci�n final.

## Evaluaci�n del Modelo

La evaluaci�n del desempe�o se realizar� mediante m�tricas multicriterio, incluyendo:

- Accuracy
- Precision
- Recall
- F1-Score por clase
- Matriz de Confusi�n
- Curvas ROC y AUC-ROC

La matriz de confusi�n ser� especialmente importante para analizar posibles confusiones entre tipos tumorales similares, particularmente entre Gliomas y Meningiomas.

---

# Cronograma del Proyecto (5 Semanas)

| Semana   | Actividades                                                                    | Fechas             |
| -------- | ------------------------------------------------------------------------------ | ------------------ |
| Semana 1 | Entendimiento del negocio, revisi�n del dataset y organizaci�n de datos        | 11 mayo - 17 mayo  |
| Semana 2 | Preprocesamiento de im�genes y an�lisis exploratorio                           | 18 mayo - 24 mayo  |
| Semana 3 | Desarrollo del modelo, implementaci�n de Attention Modules y Data Augmentation | 25 mayo - 31 mayo  |
| Semana 4 | Entrenamiento, validaci�n, Fine-Tuning y evaluaci�n de m�tricas                | 1 junio - 7 junio  |
| Semana 5 | Interpretabilidad del modelo, documentaci�n, ajustes finales y entrega         | 8 junio - 14 junio |

> **Nota:** El cronograma podr� ajustarse dependiendo del rendimiento del modelo y la complejidad de los experimentos realizados.

---

# Equipo del Proyecto

| Nombre | Rol                                        |
| ------ | ------------------------------------------ |
| Iv�n   | L�der del Proyecto y Desarrollo de Modelos |
| Andr�s | Preprocesamiento de Datos y Evaluaci�n     |
| David  | Implementaci�n, Validaci�n y Documentaci�n |

---

# Presupuesto

El proyecto contempla principalmente recursos acad�micos y computacionales, incluyendo:

- Uso de GPU o servicios en la nube para entrenamiento.
- Herramientas de desarrollo y librer�as de _Machine Learning_.
- Recursos de almacenamiento y procesamiento de datos.
- Elaboraci�n de documentaci�n y presentaci�n final.

Debido al car�cter acad�mico del proyecto, gran parte de las herramientas utilizadas ser�n de c�digo abierto.

---

# Stakeholders

| Stakeholder               | Relaci�n con el Proyecto       | Expectativas                                 |
| ------------------------- | ------------------------------ | -------------------------------------------- |
| Equipo de desarrollo      | Desarrollo t�cnico del sistema | Obtener un modelo preciso e interpretable    |
| Docente / Tutor acad�mico | Supervisi�n y evaluaci�n       | Cumplimiento de objetivos acad�micos         |
| Comunidad acad�mica       | Inter�s investigativo          | Resultados reproducibles y bien documentados |
| Profesionales m�dicos     | Validaci�n conceptual          | Predicciones comprensibles y confiables      |

---

# Riesgos del Proyecto

- Sobreajuste (_Overfitting_) debido al tama�o limitado del dataset.
- Alto costo computacional durante el entrenamiento.
- Confusi�n entre clases con caracter�sticas similares.
- Limitaciones en la interpretabilidad del modelo.
- Dependencia de la calidad y diversidad del dataset.

---

# Criterios de �xito

El proyecto ser� considerado exitoso si:

- El modelo alcanza m�tricas competitivas de clasificaci�n.
- Las predicciones presentan alta confiabilidad estad�stica.
- Se generan explicaciones visuales comprensibles.
- El sistema demuestra capacidad de generalizaci�n sobre datos de prueba.
- Se logra una adecuada interpretaci�n de las regiones relevantes para la clasificaci�n.

---

# Aprobaciones

| Aprobador              | Cargo   | Firma        | Fecha              |
| ---------------------- | ------- | ------------ | ------------------ |
| [Nombre del aprobador] | [Cargo] | ****\_\_**** | **_ / _** / **\_** |
