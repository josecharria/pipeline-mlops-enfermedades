# CHANGELOG — Reestructuración del Pipeline de MLOps

Este documento registra los cambios entre la propuesta inicial de la Semana 1 y la propuesta reestructurada.

| Componente | Propuesta inicial (Semana 1) | Propuesta reestructurada |
|---|---|---|
| Fuentes de datos | Historias clínicas, hospitales y epidemiología. | Se mantienen y se explicitan autorización, minimización, anonimización y controles de acceso. |
| Data Engineering | Calidad, limpieza y anonimización. | Se detallan validaciones, faltantes, duplicados, consistencia y almacenamiento con Azure Blob Storage. |
| Features | Variables clínicas versionadas. | Se explicita la consistencia entre transformaciones de entrenamiento e inferencia y el versionado de código/configuración. |
| Entrenamiento | Experimentos y comparación de modelos. | Se proponen Scikit-learn y XGBoost, particiones controladas y manejo del desbalance. |
| Experimentos | Metadatos y artefactos. | Se incorpora MLflow para registrar parámetros, métricas, artefactos y versiones. |
| Evaluación | Métricas, sesgos y validación clínica. | Se detallan sensibilidad, especificidad, F1, matriz de confusión, métricas por clase y revisión de falsos negativos. |
| Aprobación | Registro de modelo y estado de aprobación. | Se define una puerta formal con criterios técnicos y revisión clínica antes de producción. |
| CI/CD | Pruebas y build automatizados. | Se concreta con GitHub Actions, pruebas automatizadas y publicación de imágenes en GHCR. |
| Empaquetamiento | Docker / GHCR. | Se mantiene y se define el uso de imágenes versionadas para despliegues reproducibles. |
| Serving | Servicio de inferencia/API. | Se concreta FastAPI y dos modalidades: ejecución local con Docker y servicio cloud. |
| Nube | Sin proveedor o servicio específico. | Se propone Azure Container Apps como opción administrada para alojar el contenedor. |
| Monitoreo | Servicio, drift y desempeño. | Se separan métricas operativas, data drift y desempeño clínico cuando existan resultados confirmados. |
| Reentrenamiento | Trigger controlado, revisión y reentrenamiento. | Las alertas activan revisión; no hay reemplazo ni reentrenamiento automático sin aprobación. |
| Escalabilidad | Sin criterios de selección explícitos. | Se justifica no usar inicialmente Spark, Airflow ni Kubernetes; se reconsiderarán si la escala lo requiere. |

## Resumen de cambios

1. La propuesta pasó de bloques generales a una arquitectura con tecnologías, responsabilidades y justificaciones.
2. Se incorporó una decisión explícita de despliegue local o en la nube.
3. Se hizo explícito el control de calidad y la evaluación por clase para atender la escasez de datos de enfermedades huérfanas.
4. Se detallaron CI/CD, contenedores, API, registro de imágenes y despliegue.
5. Se precisaron supuestos, riesgos, controles y condiciones para aprobar nuevas versiones.
6. Se descartaron inicialmente tecnologías de mayor complejidad cuando no existe un requisito de escala que las justifique.

## Alcance

Esta propuesta define una arquitectura futura. No afirma que Azure Blob Storage, Azure Container Apps, FastAPI o MLflow estén desplegados actualmente. La implementación de la Unidad 2 (Flask, Docker, GitHub Actions y GHCR) sirve como experiencia y punto de partida, pero no debe confundirse con la arquitectura objetivo aquí propuesta.
