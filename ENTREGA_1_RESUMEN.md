# Entrega 1 - Planificación y obtención de datos

## Contexto

La reincidencia delictiva se analiza a partir del Censo SNEEP 2024, producido por la Dirección Nacional de Política Criminal en materia de Justicia y Legislación Penal del Ministerio de Justicia de la Nación Argentina.

El conjunto de datos es un relevamiento censal de personas privadas de la libertad con corte al 31 de diciembre de 2024. Sus microdatos son anonimizados y de acceso público.

## Objetivo general

Identificar patrones asociados a la reincidencia de personas condenadas y construir modelos descriptivos y predictivos a partir de variables sociodemográficas, jurídico-penales y de tratamiento penitenciario.

## Dataset

| Característica | Detalle |
| --- | --- |
| Registros | 67.973 |
| Variables | 86 |
| Cobertura | 24 jurisdicciones y 320 establecimientos penitenciarios |
| Formato original | OpenDocument Spreadsheet (.ods) |
| Variable de interés | `es_reincidente` |

La variable de interés contempla las categorías primario/a, reincidente según el art. 50 del Código Penal y reiterante.

## Hipótesis de trabajo

1. El tipo de delito principal presenta alto poder discriminante sobre la condición de reincidencia.
2. Un mayor nivel de instrucción se asocia con una menor probabilidad de reincidencia.
3. La participación en programas laborales y educativos se asocia con menores tasas de reincidencia.
4. La recepción de visitas se asocia negativamente con la reincidencia.

## Organización ágil

El equipo trabajó con Scrum durante cuatro sprints: planificación y adquisición de datos; ETL; modelado y evaluación; y comunicación final mediante data storytelling.

## Límites de interpretación

Los resultados son asociativos y no permiten inferir causalidad. Las visualizaciones y modelos se utilizan únicamente con fines académicos y no para tomar decisiones individuales.
