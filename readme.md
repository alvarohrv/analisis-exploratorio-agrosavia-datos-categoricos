
---
## Información del Dataset y del Análisis

**Fuente del dataset:**
AGROSAVIA – Corporación Colombiana de Investigación Agropecuaria

**Fecha de revisión:**
Enero de 2026

**Enlace al dataset original:**
[https://www.datos.gov.co/Agricultura-y-Desarrollo-Rural/Vista-Agrosavia-Municipio-Funza/x54s-e9nd/about_data](https://www.datos.gov.co/Agricultura-y-Desarrollo-Rural/Vista-Agrosavia-Municipio-Funza/x54s-e9nd/about_data)

**Nombre del archivo original:**
`vista_agrosavia_Municipio_Funza_20260111.csv`

##  Autor del análisis

**Álvaro Ruiz**
Estudiante del Tecnólogo en Análisis y Desarrollo de Software (ADSO) – SENA

##  Repositorio del proyecto

**Repositorio GitHub (notebooks y análisis):**
`analisis-exploratorio-agrosavia-datos-categoricos`

## Entorno de trabajo

El análisis fue desarrollado en un entorno reproducible compuesto por:

* Docker (ver `Dockerfile`)
* WSL con Ubuntu
* Python
* Librerías principales:
  * Pandas
  * NumPy
  * Matplotlib
  * Seaborn
  * empiricaldist

---

## 🧹 Preparación de los datos
Antes del análisis se realizó un proceso de **normalización de variables categóricas**, incluyendo:
- Corrección de mayúsculas/minúsculas
- Unificación de tildes
- Agrupación de categorías semánticamente equivalentes  
  (ej. *"No indica", "No Indica"*)
Este paso fue esencial para evitar una fragmentación artificial de categorías.

## 📊 Metodología

Dado que el dataset contiene exclusivamente variables categóricas, el análisis se centra en:

- **Probability Mass Function (PMF)** para distribuciones categóricas
- **Tablas de contingencia**
- **Distribuciones condicionadas**, tales como:
  - \( P(\text{Riego} \mid \text{Cultivo}) \)
  - \( P(\text{Topografía} \mid \text{Cultivo}) \)
  - \( P(\text{Drenaje} \mid \text{Cultivo}) \)

El enfoque es **exploratorio y descriptivo**, no inferencial ni predictivo.

## 🌱 Principales hallazgos

- El sistema de riego predominante es **aspersión**.
- Algunos cultivos hortícolas muestran prácticas de riego que podrían revisarse desde un enfoque de eficiencia hídrica y sanidad vegetal.
- La mayoría de los registros presentan **topografía plana y buen drenaje**, lo que sugiere condiciones favorables para sistemas de riego más eficientes.
- Existen limitaciones asociadas al tamaño muestral, la falta de relaciones explícitas entre variables.
- Se recomeinda indicar el tamaño por m^2 de area cultivada

## ⚠️ Limitaciones

- Dataset de tamaño reducido
- Variables exclusivamente categóricas
- Muchos valores que no aportan informacion como "no indica"


## 📌 Conclusiones

Los resultados permiten identificar patrones descriptivos y generar **hipótesis exploratorias** sobre el uso de sistemas de riego en función del cultivo y las condiciones del terreno. Sin embargo, cualquier recomendación debe complementarse con información técnica adicional y validación en campo.

---

## 📎 WEB

Puede visitar la presentacion en
https://eda-agrosavia.agrupalatam.com/ 

## 👤 Autor

**Álvaro Ruiz**  
Tecnólogo en Análisis y Desarrollo de Software (ADSO) – SENA  
Intereses: análisis de datos, agricultura, sistemas de riego, visualización y ciencia de datos aplicada.
