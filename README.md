# Reincidencia penitenciaria en Argentina - SNEEP 2024

Proyecto integrador de Ciencia de Datos de la carrera Ingeniería en Sistemas de Información, UTN Facultad Regional Córdoba.

## Objetivo

Analizar los factores sociodemográficos, jurídico-penales y de tratamiento penitenciario asociados con la reincidencia de personas condenadas en Argentina. El trabajo combina análisis exploratorio, preparación de datos y modelos de aprendizaje automático para obtener evidencia descriptiva y predictiva.

> Los resultados describen asociaciones estadísticas; no establecen relaciones causales ni deben utilizarse para decisiones automatizadas sobre personas.

## Datos

Se utiliza el **Sistema Nacional de Estadísticas sobre Ejecución de la Pena (SNEEP) 2024**, producido por la Dirección Nacional de Política Criminal en materia de Justicia y Legislación Penal del Ministerio de Justicia de la Nación Argentina.

- Cobertura: censo nacional de personas privadas de la libertad, con corte al 31 de diciembre de 2024.
- Volumen original: 67.973 registros y 86 variables.
- Unidad de análisis: persona privada de la libertad.
- Fuente: microdatos anonimizados publicados como datos abiertos por el Ministerio de Justicia de la Nación.

El archivo original no se versiona en este repositorio. Para reproducir el proyecto, descargalo desde el portal oficial y colocálo en `data/raw/`. Esto evita duplicar microdatos sensibles aun cuando sean públicos y mantiene la referencia a la fuente primaria.

## Preguntas de análisis

1. ¿Qué variables se asocian con la condición de reincidencia?
2. ¿Qué desempeño tienen distintos modelos al clasificar la condición de reincidencia?
3. ¿Cómo varían los patrones según variables sociodemográficas, jurídicas, institucionales y de tratamiento?

## Flujo de trabajo

1. Planificación ágil con Scrum y definición de objetivos analíticos.
2. Exploración, limpieza, tratamiento de valores faltantes e inconsistencias.
3. Selección y transformación de variables para construir el dataset objetivo.
4. Entrenamiento y evaluación comparativa de modelos de machine learning.
5. Comunicación de resultados mediante informe técnico y data storytelling.

## Estructura

```text
data/           # Instrucciones y, opcionalmente, muestras no sensibles
notebooks/      # Notebooks reproducibles de ETL, análisis y modelado
reports/        # Informes, presentaciones y material de difusión
```

## Cómo reproducirlo

1. Creá un entorno de Python.
2. Instalá las dependencias con `pip install -r requirements.txt`.
3. Descargá los microdatos SNEEP 2024 desde su fuente oficial y guardalos en `data/raw/`.
4. Ejecutá los notebooks en orden numérico.

## Equipo

Grupo 13 - Curso 5K1, 2026.

- Magalí Bruno
- Diego Felipe Gutiérrez
- Santiago Pérez
- María Emilia Rodríguez Brizuela
- Micaela Sol Acuña

## Atribución

Dirección Nacional de Política Criminal en materia de Justicia y Legislación Penal (2025). *Informe SNEEP 2024 - Sistema Nacional de Estadísticas sobre Ejecución de la Pena*. Ministerio de Justicia de la Nación, República Argentina.

## Uso responsable

Los microdatos se encuentran anonimizados y son de acceso público. Aun así, este proyecto evita reidentificación, no presenta resultados sobre grupos muy pequeños y no propone utilizar los modelos para decisiones individuales.
