# Propuesta reestructurada de Pipeline de MLOps para clasificación de enfermedades comunes y huérfanas

## 1. Resumen ejecutivo

Se propone una arquitectura de MLOps para desarrollar, validar, desplegar y mantener un modelo que, a partir de información clínica y síntomas de un paciente, estime la posibilidad de que presente alguna de las enfermedades consideradas. La solución contempla enfermedades comunes, con mayor disponibilidad esperada de datos, y enfermedades huérfanas, caracterizadas por la escasez de registros.

La arquitectura separa el **desarrollo y entrenamiento offline** de la **inferencia en producción**. El entrenamiento se ejecuta cuando existen nuevos datos validados o se justifica actualizar el modelo. En producción, el profesional de salud podrá utilizarlo de dos maneras: ejecutándolo localmente mediante Docker o enviando solicitudes a un servicio alojado en la nube.

La propuesta prioriza tecnologías interoperables y de complejidad proporcional al problema. No se plantea inicialmente procesamiento distribuido con Spark ni orquestación con Airflow, porque el enunciado no establece volúmenes masivos ni una frecuencia de procesamiento que justifique esa infraestructura.

**Alcance:** herramienta de apoyo a la decisión clínica. La predicción no constituye un diagnóstico ni reemplaza el criterio del profesional.

## 2. Problema, alcance y supuestos

### 2.1 Problema

La información clínica puede ser abundante para enfermedades comunes y limitada para enfermedades huérfanas. Se requiere desarrollar un modelo que utilice datos y síntomas del paciente para estimar si existe posibilidad de que presente alguna de las enfermedades consideradas. La escasez y el desbalance de datos pueden afectar el aprendizaje y, especialmente, la identificación de enfermedades poco representadas. Por ello, la evaluación no debe depender únicamente de una métrica global.

### 2.2 Supuestos de diseño

1. Los datos clínicos se obtendrán de instituciones o fuentes autorizadas y su uso contará con las aprobaciones correspondientes.
2. La información identificable será minimizada o anonimizada antes del entrenamiento. El acceso a datos y modelos estará restringido según roles.
3. Los datos serán principalmente estructurados o podrán transformarse a variables estructuradas. La propuesta inicial no contempla procesamiento masivo de imágenes médicas ni texto clínico libre.
4. Habrá más registros de enfermedades comunes que de enfermedades huérfanas. Se evaluarán explícitamente el desbalance y el desempeño por clase.
5. El entrenamiento será offline y se ejecutará bajo demanda: ante nuevos datos validados, cambios relevantes o una necesidad justificada de actualización.
6. La inferencia será principalmente bajo solicitud del médico (online, petición-respuesta). También podrá ejecutarse el contenedor localmente cuando el equipo disponga de recursos suficientes.
7. La conectividad, capacidad de cómputo y políticas de seguridad de cada institución determinarán si se utiliza la modalidad local o cloud.
8. No habrá reentrenamiento automático directo en producción. Toda nueva versión deberá superar pruebas técnicas y revisión clínica.
9. Los resultados reales y desenlaces de los pacientes pueden no estar disponibles en el momento de la predicción. El monitoreo clínico dependerá de la disponibilidad posterior de resultados confirmados.

## 3. Arquitectura propuesta

El diagrama general se encuentra en [`diagramas/pipeline-enfermedades.png`](diagramas/pipeline-enfermedades.png).

### 3.1 Ingesta, almacenamiento y preparación de datos

**Entradas:** historias clínicas, registros hospitalarios y fuentes epidemiológicas autorizadas.

Se reciben los datos, se valida su estructura, se revisan valores faltantes, duplicados, rangos y consistencia entre variables. Se realiza minimización y anonimización de la información identificable. Después se generan conjuntos de datos aptos para análisis y entrenamiento.

**Tecnologías:** Python y Pandas para validación y transformación; Azure Blob Storage como almacenamiento de archivos y conjuntos de datos. GitHub mantiene el código de preparación; los datos clínicos no se almacenan en el repositorio.

**Justificación:** Pandas facilita el trabajo con datos tabulares y la reproducibilidad del procesamiento. Blob Storage desacopla el almacenamiento del entorno de entrenamiento y permite ampliar la capacidad sin administrar infraestructura propia.

### 3.2 Ingeniería de características y versionado

Se construyen variables a partir de los datos clínicos disponibles, por ejemplo, características relacionadas con síntomas, duración, severidad y antecedentes, siempre que estén presentes y hayan sido aprobadas por el equipo clínico. Las transformaciones aplicadas durante el entrenamiento deben ser las mismas utilizadas en inferencia.

Se versionarán el código, las configuraciones, las definiciones de variables y las referencias a los conjuntos de datos. Los datos sensibles permanecerán en almacenamiento controlado y no en GitHub.

**Tecnologías:** Python/Pandas para transformaciones; Git/GitHub para código y configuraciones; MLflow para registrar ejecuciones y artefactos.

**Justificación:** separar el versionado del código del almacenamiento de datos evita exponer información clínica y permite identificar con qué datos, transformaciones y parámetros se obtuvo cada modelo.

### 3.3 Entrenamiento y experimentación offline

Se entrenarán y compararán modelos de clasificación apropiados para datos tabulares. Como punto de partida se proponen Scikit-learn y XGBoost. Se establecerán particiones de entrenamiento, validación y prueba evitando fugas de información entre pacientes o instituciones cuando corresponda.

Debido a la escasez de ejemplos de enfermedades huérfanas, se estudiarán estrategias para manejar el desbalance y se documentarán sus limitaciones. Las técnicas de balanceo se aplicarán únicamente sobre los datos de entrenamiento, nunca sobre validación o prueba.

**Tecnologías:** Python, Scikit-learn y XGBoost para modelamiento; MLflow para registrar parámetros, métricas, artefactos y versiones.

**Justificación:** son herramientas compatibles con clasificación tabular y permiten comenzar con una arquitectura sencilla. MLflow aporta trazabilidad para comparar experimentos y recuperar los resultados que respaldan la selección.

### 3.4 Evaluación y aprobación del modelo

La selección no se basará exclusivamente en exactitud. Se analizarán matriz de confusión, sensibilidad (recall), especificidad, precisión, F1-score y, cuando sea pertinente, PR-AUC/ROC-AUC. Se reportarán resultados por enfermedad o clase, prestando especial atención a las enfermedades huérfanas y a los falsos negativos.

También se revisarán calibración, estabilidad, tiempos de inferencia y requisitos de recursos. Los umbrales y criterios mínimos deberán definirse con profesionales clínicos antes de considerar el modelo apto para uso.

**Puerta de aprobación:** si el modelo no cumple los criterios acordados, vuelve a experimentación. Si los cumple, se registra una versión candidata y se solicita revisión clínica. Solo una versión aprobada pasa a despliegue.

**Tecnologías:** Scikit-learn para métricas y validación; MLflow para conservar resultados y artefactos; revisión documentada por el equipo clínico.

**Justificación:** una métrica agregada puede ocultar un desempeño deficiente en una enfermedad poco frecuente. La revisión por clase y la aprobación clínica son controles esenciales.

### 3.5 Empaquetamiento, CI/CD y registro

El modelo aprobado, junto con sus dependencias y el servicio de inferencia, se empaqueta en una imagen Docker. Los cambios de código pasan por pruebas automatizadas antes de construir y publicar una nueva imagen.

**Tecnologías:** Docker; GitHub Actions para integración y entrega continuas; GitHub Container Registry (GHCR) para almacenar imágenes versionadas.

**Justificación:** Docker reduce diferencias entre entornos locales y cloud. GitHub Actions automatiza pruebas y construcción; GHCR centraliza las imágenes. Las imágenes deben etiquetarse con una versión identificable; `latest` no debe ser la única referencia para despliegues controlados.

### 3.6 Despliegue e inferencia: local o nube

Se propone FastAPI para exponer una API REST que reciba las variables clínicas requeridas y devuelva la predicción junto con la versión del modelo.

Se contemplan dos modalidades:

- **Ejecución local:** el médico o la institución descarga una imagen Docker aprobada y la ejecuta en un equipo que cumpla los requisitos mínimos. La inferencia se realiza localmente, sin enviar los datos del paciente a un servicio externo durante la predicción.
- **Servicio en la nube:** la misma imagen se despliega en Azure Container Apps. El médico o el sistema institucional consume la API mediante una conexión autenticada y cifrada.

**Justificación:** FastAPI ofrece una interfaz ligera para solicitudes y respuestas; Docker permite reutilizar el mismo artefacto en ambas modalidades. Azure Container Apps reduce la necesidad de administrar servidores o un clúster Kubernetes para una carga inicial cuyo volumen no está especificado.

La elección entre modalidad local y cloud dependerá de conectividad, políticas institucionales, privacidad, capacidad del equipo y volumen de solicitudes. Antes de producción se deberán definir autenticación, autorización, cifrado, límites de uso y políticas de retención de registros.

### 3.7 Monitoreo y ciclo de mejora

Se registrarán métricas operativas como disponibilidad, latencia, errores, volumen de solicitudes y uso de recursos. Cuando se disponga de datos posteriores y resultados clínicos confirmados, se evaluará el desempeño real del modelo y su posible degradación. También se vigilarán cambios en la distribución de las variables de entrada (data drift).

Una alerta no provocará un reemplazo automático del modelo. Activará una revisión del equipo responsable, que decidirá si se requiere recolectar más datos, investigar un problema de calidad, reentrenar o mantener la versión actual.

**Tecnologías:** registros de aplicación y métricas del servicio; Python para análisis periódico; MLflow para comparar la nueva versión con la aprobada.

**Justificación:** se separa el monitoreo operativo del desempeño clínico. Que el servicio esté disponible no significa que el modelo siga siendo clínicamente adecuado. La actualización controlada evita introducir versiones no validadas.

## 4. Decisiones tecnológicas y alternativas

| Necesidad | Decisión inicial | Alternativa no priorizada | Motivo |
|---|---|---|---|
| Preparación tabular | Pandas | Spark | No se especifica volumen masivo que requiera procesamiento distribuido. |
| Modelos | Scikit-learn / XGBoost | Deep learning complejo | Se parte de variables clínicas estructuradas; se compararán modelos antes de aumentar complejidad. |
| Experimentos | MLflow | Plataforma MLOps administrada completa | MLflow aporta trazabilidad y portabilidad para una primera implementación. |
| API | FastAPI | Flask | FastAPI ofrece validación de esquemas y documentación automática; ambas serían viables. |
| Contenedores | Docker | Kubernetes | No se ha definido una escala que justifique administrar un orquestador. |
| CI/CD | GitHub Actions | Otra plataforma CI/CD | Ya se utilizó en la entrega anterior y se integra con GitHub y GHCR. |
| Cloud | Azure Container Apps | Azure Kubernetes Service | Menor carga operativa para un servicio contenerizado de escala inicial. |
| Orquestación | Ejecución bajo demanda/programada | Airflow | No se requiere por ahora un DAG complejo ni procesamiento diario masivo. |

Las alternativas no se consideran incorrectas; simplemente no se justifican con los requisitos y supuestos actuales. La arquitectura podrá evolucionar si se conocen volúmenes, concurrencia, latencia o necesidades de integración institucional más exigentes.

## 5. Riesgos y controles

- **Escasez de datos huérfanos:** reportar métricas por clase, documentar incertidumbre y no afirmar confiabilidad para clases con evidencia insuficiente.
- **Desbalance:** comparar estrategias de entrenamiento y evaluar con conjuntos de prueba representativos.
- **Privacidad:** anonimización, minimización, acceso por roles, cifrado y políticas de retención.
- **Falsos negativos:** definir métricas y umbrales con expertos clínicos; presentar el resultado como apoyo y no como diagnóstico.
- **Deriva o degradación:** monitoreo, revisión periódica y aprobación formal de nuevas versiones.
- **Diferencias entre entornos:** utilizar la misma imagen Docker y pruebas automatizadas antes de publicar y desplegar.

## 6. Conclusión y decisión solicitada

La arquitectura permite desarrollar el modelo de manera reproducible, evaluar su comportamiento en enfermedades comunes y huérfanas, y ofrecer inferencia tanto local como en la nube. Utiliza componentes modulares y tecnologías interoperables, evitando infraestructura distribuida que no está justificada por los requisitos conocidos.

**Decisión solicitada al comité de arquitectura:** aprobar una primera implementación basada en Python/Pandas, Scikit-learn/XGBoost, MLflow, Docker, FastAPI, GitHub Actions, GHCR y Azure Container Apps, condicionada a definir con el equipo clínico los datos autorizados, los criterios de aceptación por enfermedad, los requisitos de privacidad y los recursos mínimos para ejecución local.
