# Etapa 2
# Sección 3. (25%) Desarrollo de la aplicación y justificación

## 3.1 Usuario/rol, proceso de negocio e importancia

**Usuario objetivo**

* **Analista de participación ciudadana** (operativo): revisa PQRs, encuestas y reportes de la comunidad.
* **Jefe de planeación / coordinador de proyectos** (gestión): prioriza acciones por ODS y hace seguimiento a metas.

**Conexión con el proceso**

* La entidad recibe alto volumen de textos abiertos (PQRs, redes, formularios, encuestas).
* La aplicación **etiqueta automáticamente** cada texto en **ODS1 (pobreza), ODS3 (salud) u ODS4 (educación)** para:

  * **Priorizar** casos y asignar responsables.
  * **Alimentar tableros** con indicadores por ODS/territorio/fuente.
  * **Monitorear tendencias** y soportar la toma de decisiones.

**Importancia**

* Reduce tiempos de lectura manual y **homogeneiza criterios** de clasificación.
* Acelera la **toma de decisiones basada en evidencia**.
* Habilita **aprendizaje continuo**: el experto puede corregir y **re-entrenar** el modelo con su semántica institucional.

---

## 3.2 Desarrollo de la aplicación

### Alcance funcional

* **Predicción**: el usuario ingresa uno o varios textos (uno por línea).
  La app devuelve **ODS predicho** y **scores** por clase (confianza no calibrada).
* **Módulo experto**: carga un CSV `textos,labels` para **re-entrenar** el modelo.
* **Clases soportadas**: **ODS1 / ODS3 / ODS4** (la API filtra y valida etiquetas).

### Arquitectura técnica (MVP)

* **Backend (FastAPI)**

  * `POST /predict` → body: `{"texts": ["..."]}` → respuesta:

    ```json
    [
      {
        "text": "ejemplo",
        "prediction": "ODS3",
        "scores": {"ODS1": 0.12, "ODS3": 0.71, "ODS4": 0.17}
      }
    ]
    ```
  * `POST /retrain` → body: `{"texts":[...], "labels":[...]}` → actualiza y persiste el modelo; devuelve métricas si hay datos suficientes para validación.
  * `GET /health` y `GET /version` → observabilidad y verificación de modelo activo (base vs reentrenado).
  * **Modelo**: `Pipeline( preprocesamiento → TfidfVectorizer → LinearSVC )`.
  * **Scores**: derivados de `decision_function` con *softmax* (**no calibrados**).
* **Frontend (HTML/JS estático)**

  * Textarea, botón **Clasificar**, tabla con **barras de confianza** por ODS.
  * Sección **Reentrenar (experto)** para subir CSV `textos,labels` (separador `,` o `;`).
  * Campo editable de **API URL** y estado de conexión.

### Esquema de datos para reentrenamiento

* CSV con cabeceras exactas: **`textos,labels`** (UTF-8).
* **Labels permitidos**: `ODS1`, `ODS3`, `ODS4`.
* Recomendación: mínimo **20 ejemplos por clase** para evaluar con *hold-out* estratificado.

### Interpretación de “probabilidades”

* Los **scores** son una **aproximación de confianza** (no `predict_proba` real).
* Para producción se recomienda **calibración** (p. ej., Platt o `CalibratedClassifierCV`) si se usarán umbrales de decisión.

---

## 3.3 Recursos informáticos requeridos

### Entrenamiento / re-entrenamiento

* **CPU**: 2–4 vCPU.
* **RAM**: 8–16 GB (spaCy + TF-IDF con vocabulario ~5k).
* **Disco**: 1–2 GB para dataset y artefactos `.pkl`.
* **Tiempo**: segundos/minutos según tamaño del corpus y si se usa lematización.

### Ejecución / serving

* **CPU**: 1–2 vCPU.
* **RAM**: 2–4 GB.
* **Concurrencia**: baja/media (Uvicorn/Gunicorn).
* **Persistencia**: modelos en `/pipeline/*.pkl`, históricos en `/data` (CSV recomendado por rendimiento).

---

## 3.4 Integración y despliegue

### Integración con procesos

* **Entrada**: PQRs/encuestas desde BD o exportaciones CSV.
* **Procesamiento**: la API clasifica por ODS.
* **Salida**: etiquetas ODS hacia **BI** (Power BI/Metabase) y flujos operativos (mesa de ayuda/CRM).

### Despliegue (mínimo viable)

1. **API**: contenedor Docker con Uvicorn/Gunicorn + variables de entorno (rutas, puerto).
2. **Front estático**: Nginx, S3/Static Website o Vercel/Netlify.
3. **CI/CD**: build & push de imagen; rollback con artefactos `.pkl` versionados.
4. **Backups**: `/pipeline` y `/data` (retención semanal/mensual).

---

## 3.5 Riesgos y mitigaciones

| Riesgo                                           | Impacto                                      | Mitigación                                                                     |
| ------------------------------------------------ | -------------------------------------------- | ------------------------------------------------------------------------------ |
| Datos desbalanceados o clases con pocas muestras | Métricas inestables; errores al estratificar | Mínimos por clase (≥20); muestreo estratificado; recolección continua de datos |
| Scores no calibrados                             | Sobre/infra-confianza en umbrales            | Calibración (Platt/`CalibratedClassifierCV`) y comunicación de limitaciones    |
| Sesgos del dataset                               | Predicciones sesgadas por fuente/territorio  | Auditoría periódica, *feedback* humano, reentrenos programados                 |
| Deriva del lenguaje (cambios en temas)           | Caída de desempeño con el tiempo             | Monitoreo de *drift*, alertas y reentrenos trimestrales/mensuales              |
| Privacidad de textos                             | Riesgo de filtración de datos sensibles      | Anonimización, control de accesos, cifrado en reposo y tránsito                |
| Indisponibilidad del servicio                    | Interrupción operativa                       | Health checks, logs, *graceful restart*, fallback a modelo base                |

---

## 3.6 Procedimiento de uso

1. **Clasificar**

   * Abrir el front, pegar textos (uno por línea), presionar **Clasificar**.
   * Revisar **ODS predicho** y **scores** por clase.

2. **Re-entrenar (experto)**

   * Preparar CSV `textos,labels` con `labels ∈ {ODS1, ODS3, ODS4}`.
   * Cargar el archivo en el front (sección Reentrenar) y ejecutar.
   * Si el dataset es suficiente, se reportan **métricas**; si no, se reentrena sin *hold-out* y no se muestran métricas para evitar estimaciones poco confiables.

---

## 3.7 Pruebas y criterios de aceptación

* **Funcionalidad**:

  * `/predict` responde con `{prediction, scores}` para cada texto.
  * `/retrain` acepta CSV o arrays y persiste el modelo reentrenado.
* **Exactitud mínima (MVP)**:

  * F1-macro ≥ 0.65 en *hold-out* interno con ≥20 ejemplos por clase.
* **Usabilidad**:

  * Front responde en < 2 s por lote pequeño (≤50 textos).
* **Robustez**:

  * CSV con `,` o `;`, ignora BOM; valida cabeceras `textos,labels`.
* **Observabilidad**:

  * `/health` OK y `/version` muestra el modelo activo (base vs reentrenado).

---

## 3.8 Trabajo futuro

* **Calibración de probabilidades** y definición de umbrales por clase.
* **Feedback por instancia** en el front (guardar correcciones sin CSV).
* **Evaluación continua** (dashboards de calidad y *drift*).
* **Extensión a más ODS** con curaduría y gobernanza de datos.
* **Despliegue con HTTPS** y autenticación para el módulo experto.

---

# Sección 4 - Resultados

- En este link se puede ver el video con los resultados solicitados: https://www.youtube.com/watch?v=kCwFbrGMaz4

---

# Sección 5 - Trabajo en Equipo

- # Sección 5. (10%) Trabajo en equipo

## 5.1 Integrantes

* **Juan Pablo Rivera**
* **Gabriel Padilla**

---

## 5.2 Roles por integrante

| Integrante            | Roles                                                                                                                         |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **Juan Pablo Rivera** | **Líder de proyecto**, **Ingeniero de datos**                                                                                 |
| **Gabriel Padilla**   | **Ing. de software – diseño de la aplicación y resultados (video)**, **Ing. de software – desarrollo de la aplicación final** |

---

## 5.3 Tareas realizadas

> Todas las tareas de análisis, decisiones de modelado, validación y documentación se realizaron **en conjunto** por ambos integrantes. A continuación, el desglose por frente principal:

* **Gestión del proyecto (conjunto)**

  * Definición de alcance, criterios de aceptación y cronograma.
  * Seguimiento de avances, control de versiones y entregables.

* **Datos y modelo (conjunto)**

  * Limpieza y normalización de textos, preparación de dataset ODS1/ODS3/ODS4.
  * Entrenamiento del pipeline `Preprocesamiento → TF-IDF → LinearSVC`.
  * Evaluación y registro de métricas internas, curaduría de ejemplos de prueba.

* **Aplicación y resultados (conjunto)**

  * Diseño del **front** minimal (clasificar + barras de confianza + reentrenar).
  * Exposición de la **API** (`/predict`, `/retrain`, `/health`, `/version`) y CORS.
  * Elaboración del guion del video y narrativa para resultados/impacto.

> Responsables formales por rol: Juan Pablo (liderazgo e ingeniería de datos) y Gabriel (diseño de app, video y desarrollo de la app final).

---

## 5.4 Algoritmos / modelos trabajados

* **Clasificación de texto multiclase (ODS1/ODS3/ODS4)** con **SVM lineal (LinearSVC)** sobre **TF-IDF** dentro de un **`sklearn.Pipeline`**.
* Preprocesamiento: normalización, limpieza, stopwords, lematización (spaCy), vectorización TF-IDF.

---

## 5.5 Horas dedicadas

| Integrante        |    Horas |
| ----------------- | -------: |
| Juan Pablo Rivera | **10 h** |
| Gabriel Padilla   | **10 h** |
| **Total**         | **20 h** |

---

## 5.6 Retos enfrentados y soluciones

* **Compatibilidad de entornos y dependencias (spaCy / scikit-learn / joblib):**
  *Solución:* pin de versiones, carga robusta de rutas relativas en API, y script de instalación rápida (requirements) con verificación de modelo `pkl`.

* **Manejo de “probabilidades” en SVM (sin `predict_proba`):**
  *Solución:* uso de `decision_function` + *softmax* para mostrar **confianza no calibrada** en el front y documentación clara de su interpretación; propuesta de calibración como trabajo futuro.

---

## 5.7 Distribución de puntos (100)

| Integrante        | Puntos |
| ----------------- | -----: |
| Juan Pablo Rivera | **50** |
| Gabriel Padilla   | **50** |

> La distribución es **equitativa**, dado el compromiso en resultados, calidad de la contribución y cumplimiento de responsabilidades.

---

## 5.8 Reuniones del grupo

| Fecha          | Tipo                     | Objetivo                                                           | Principales decisiones / productos                                                    |
| -------------- | ------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| **2025-10-06** | Lanzamiento y planeación | Definir roles, alcance, criterios de aceptación, y plan de trabajo | Canvas de tareas, cronograma, elección de SVM+TF-IDF                                  |
| **2025-10-08** | Seguimiento #1           | Avance en datos y primer pipeline                                  | Validación de preprocesamiento y estructura de carpetas                               |
| **2025-10-10** | Seguimiento #2           | Integración API+Front y pruebas locales                            | Endpoints estables (`/predict`, `/retrain`), CSV de reentrenamiento y guion del video |
| **2025-10-13** | Finalización             | Consolidar entrega y wiki                                          | Revisión de demo, documentación Sección 3–5 y checklist de video                      |

---

## 5.9 Puntos a mejorar para la siguiente entrega

* Incorporar **calibración de probabilidades** y métricas automáticas post-reentrenamiento.
* Añadir **autenticación** al módulo de reentrenamiento y registro de auditoría.
* Automatizar **tests de regresión** (predicción estable por texto de referencia).
* Integrar **tableros de evaluación continua** (calidad y *drift*).


---

# Etapa 1 - Proyecto Inteligencia de Negocios  
### Grupo 27  
**Autores:** Gabriel Padilla, Juan Pablo Rivera  

---

## Sección 1. (20%) Documentación del proceso de aprendizaje automático  

Para esta sección se completó el **Canvas de Aprendizaje Automático** siguiendo la adaptación de *OWNML MACHINE LEARNING CANVAS* (CRISP-ML(Q): The ML Lifecycle Process).  

📎 **Canvas del proyecto (PDF):**  
[Descargar Canvas de Aprendizaje Automático](./canvas_model.pdf)

---

## Sección 2. (20%) Entendimiento y preparación de los datos

En esta etapa se realizó un **perfilamiento de los datos** con el fin de analizar su calidad, consistencia y completitud. El proceso incluyó las siguientes tareas:

1. **Exploración inicial de los datos**  
   - Identificación de columnas relevantes para el problema de clasificación de texto.  
   - Revisión de valores nulos, duplicados y distribución de las variables.  
   - Análisis descriptivo para entender la representatividad de cada clase.

2. **Calidad de los datos**  
   - Se verificó la existencia de inconsistencias en los registros (ejemplo: textos vacíos o mal codificados).  
   - Se eliminaron valores duplicados y se estandarizaron entradas inconsistentes.  
   - Se revisó la distribución de las clases para evaluar si existía desbalance.

3. **Tratamiento de los datos**  
   - **Limpieza de texto:** conversión a minúsculas, eliminación de caracteres especiales y stopwords.  
   - **Tokenización:** segmentación del texto en palabras para facilitar el análisis.  
   - **Lematización/Stemming:** reducción de las palabras a su forma raíz para mejorar la representación.  
   - **Vectorización:** uso de representaciones como *TF-IDF* para transformar el texto en vectores numéricos.  

4. **Transformaciones aplicadas según los algoritmos seleccionados**  
   - Para **Naive Bayes Multinomial**, se empleó TF-IDF como representación de texto, dado que este modelo se beneficia de frecuencias normalizadas.  
   - Para **Regresión Logística** y **SVM**, también se utilizó TF-IDF, asegurando que las variables tuvieran la misma escala para optimizar la convergencia y precisión.  

5. **Preparación final de los datos**  
   - División del dataset en **conjunto de entrenamiento y prueba** con una proporción de 80/20.  
   - Validación cruzada en la etapa de modelado para asegurar generalización.  
   - Exportación de los datos procesados para su uso en los diferentes algoritmos.  

En conclusión, el proceso de **entendimiento y preparación de los datos** permitió garantizar que la información utilizada en el modelado fuera **limpia, balanceada y transformada** adecuadamente, alineada con las técnicas y algoritmos definidos para resolver el problema planteado.


---


## Sección 3. (20%) Modelado y selección del modelo final

En esta etapa se entrenaron y evaluaron tres algoritmos de clasificación de texto: **Naive Bayes Multinomial**, **Regresión Logística** y **SVM (Support Vector Machine)**. El proceso incluyó los siguientes pasos:

1. **Definición de los modelos a entrenar**
   - **Naive Bayes Multinomial (NB):** Modelo probabilístico simple basado en la independencia condicional de las palabras.  
   - **Regresión Logística (LR):** Modelo lineal discriminativo utilizado para clasificación binaria y multiclase, optimizado mediante gradiente descendente.  
   - **SVM (Support Vector Machine):** Modelo que busca un hiperplano óptimo para separar las clases maximizando el margen entre ellas.

2. **Pipeline de entrenamiento**
   - Transformación de texto mediante **TF-IDF** para todos los modelos.  
   - División del dataset en **conjunto de entrenamiento (80%) y prueba (20%)**.  
   - Validación cruzada para evaluar estabilidad del rendimiento.  
   - Optimización de hiperparámetros en Regresión Logística y SVM.  

3. **Resultados obtenidos (métrica F1-macro)**

| Modelo               | F1-macro |
|-----------------------|----------|
| Naive Bayes          | 0.9353   |
| Regresión Logística  | 0.9577   |
| SVM                  | 0.9631   |

4. **Interpretación de resultados**
   - **Naive Bayes:** Alcanzó un rendimiento aceptable (F1 ≈ 0.93), aunque con limitaciones en clases minoritarias.  
   - **Regresión Logística:** Mejoró notablemente el rendimiento (F1 ≈ 0.96), mostrando balance entre precisión y recall.  
   - **SVM:** Obtuvo el mejor desempeño (F1 ≈ 0.963), con mayor capacidad para distinguir entre clases y reduciendo errores en la matriz de confusión.

5. **Selección del modelo final**
   - Se seleccionó **SVM (Support Vector Machine)** como el modelo final debido a:
     - Su mayor **F1-macro**.  
     - Balance óptimo entre precisión y recall.  
     - Mejor generalización y robustez frente a casos ambiguos.  

Este modelo será utilizado en las siguientes etapas del proyecto para la implementación y validación final.

### Contribución de los integrantes
- **Naive Bayes Multinomial:** desarrollado por **Juan Pablo Rivera**.  
- **Regresión Logística:** desarrollada por **Gabriel Padilla**.  
- **SVM:** implementado y ajustado en conjunto por **Gabriel Padilla y Juan Pablo Rivera**.
---
## Sección 4. (18%) Resultados
- Video resultados del proyecto: https://youtu.be/Trh6JuX15HY?si=YF9lVOxjVagOTmKO
---

## Sección 5. (8%) Trabajo en equipo

### Roles y responsabilidades
- **Gabriel Padilla**  
  - Rol: Líder de proyecto y Líder de negocio.  
  - Tareas realizadas: Implementación del modelo de **Regresión Logística**, participación conjunta en el modelo **SVM**, procesamiento de los datos, apoyo en la documentación y estructuración de la wiki.  
  - Tiempo dedicado: ~10 horas.  
  - Retos enfrentados: Coordinación general del proyecto, reinstalación del kernel de Jupyter y ajuste de dependencias.  
  - Uso de ChatGPT: Comprensión del problema, desglose de la metodología, apoyo en la escritura en formato Markdown y estructuración de la wiki. Uso de GitHub Copilot para apoyo en sintaxis de programación.

- **Juan Pablo Rivera**  
  - Rol: Líder de datos y Líder de analítica.  
  - Tareas realizadas: Implementación del modelo de **Naive Bayes**, participación conjunta en el modelo **SVM**, limpieza de datos, apoyo en la documentación y validación de resultados.  
  - Tiempo dedicado: ~10 horas.  
  - Retos enfrentados: Problemas con librerías en el entorno, reinstalación del kernel de Jupyter y resolución de inconsistencias de datos.  
  - Uso de ChatGPT: Consulta de algoritmos, guía del modelado, explicación de métricas y apoyo en la documentación en Markdown. Uso de GitHub Copilot para asistencia en programación.

### Distribución de puntos
La distribución de 100 puntos entre los integrantes se realizó de manera equitativa, dado que ambos contribuyeron en partes complementarias del proyecto:

- Gabriel Padilla: **50 puntos**  
- Juan Pablo Rivera: **50 puntos**

### Puntos a mejorar
- Optimizar el tiempo de reuniones y coordinación.  
- Mejorar la organización del repositorio para separar claramente código, datos y documentación.  
- Ampliar el uso de métricas adicionales para validar los modelos.  

