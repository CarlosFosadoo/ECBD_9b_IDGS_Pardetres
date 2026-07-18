# ECBD_9b_IDGS_Pardetres
Proyecto de clase con las practicas que se realizaran en equipo 
# 📊 Práctica 01: Generación de Dataset Clínico Simulado

## 👤 Autor

Carlos Fosado

---

## 🎯 Objetivo General

Generar un dataset clínico simulado con información de **5,000 pacientes generales del estado de Puebla**, con el propósito de utilizarlo en prácticas posteriores de análisis de datos, visualización y modelos de clasificación supervisada.

---

## 🧾 Descripción del Proyecto

Este proyecto consiste en la creación de una base de datos ficticia con información clínica, demográfica y geográfica de pacientes.

Los datos fueron generados con fines exclusivamente académicos, evitando el uso de información real o sensible.

El dataset incluye variables relacionadas con:

* Datos personales
* Indicadores de salud
* Factores de riesgo
* Ubicación geográfica

---


## 🧬 Contexto del Dataset

El dataset representa pacientes generales del estado de Puebla, México.

Los datos son completamente simulados y fueron diseñados para imitar condiciones reales en el ámbito clínico.

---

## 📋 Atributos del Dataset

Algunas de las variables incluidas son:

* Edad
* Sexo
* Peso
* Estatura
* IMC
* Glucosa en ayunas (mg/dL)
* Presión arterial sistólica y diastólica
* Colesterol
* Municipio
* Latitud
* Longitud
* Riesgo cardiovascular

---

## ⚙️ Reglas de Generación de Datos

Se definieron rangos realistas para cada variable:

* Edad: 0 – 100 años
* IMC: 15 – 40
* Glucosa: 70 – 200 mg/dL
* Presión sistólica: 90 – 180 mmHg
* Colesterol: 120 – 300 mg/dL

Los valores fueron generados de forma aleatoria dentro de estos rangos para simular condiciones reales.

---

## 🎯 Variable Objetivo

Se definió la variable:

**Riesgo_Cardiovascular**

Clasificación multiclase:

* Bajo
* Medio
* Alto

Esta variable será utilizada en prácticas posteriores de aprendizaje supervisado.

---

## 🧪 Generación del Dataset

El dataset fue generado utilizando Python (Pandas y funciones aleatorias), creando registros simulados de pacientes.

Se construyó un total de **5,000 registros**.

---

## 💾 Formato de Almacenamiento

El dataset se encuentra en formato:

```
data/dataset_clinico.csv
```

---

## 📊 Validación del Dataset

Se realizaron las siguientes verificaciones:

* ✔ Dimensiones correctas (5,000 registros)
* ✔ Tipos de datos adecuados
* ✔ Nombres de columnas consistentes
* ✔ Búsqueda de valores nulos
* ✔ Eliminación de duplicados
* ✔ Validación de rangos clínicos
* ✔ Validación de datos geográficos (Puebla)

---

## 📈 Análisis Exploratorio (EDA)

Se realizaron análisis básicos como:

* Estadísticas descriptivas (media, mínimo, máximo)
* Distribución de variables
* Conteo por categorías
* Visualizaciones (histogramas y gráficas de barras)

---

## ❤️ Distribución del Riesgo Cardiovascular

Se analizó la cantidad de pacientes por nivel de riesgo:

* Bajo
* Medio
* Alto

Esto permite identificar tendencias dentro del dataset.

---

## 🚀 Evidencias del Proyecto

El repositorio incluye:

* Dataset en formato CSV
* Notebook de Jupyter con análisis
* README documentado
* Estructura organizada del proyecto
* Commits progresivos

---

## ⚠️ Nota Importante

Este dataset es completamente simulado y fue creado únicamente con fines educativos.
No representa datos reales de pacientes.
