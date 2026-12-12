# Actividad física, calidad del sueño y glucosa en ayunas

Actividad final del curso de Sistematización y Métodos Estadísticos (Universidad Privada San Juan Bautista).

**Autora:** Samira Pariachi Nieto

## Descripción del proyecto

Análisis estadístico reproducible de una base de datos de 90 participantes (datos simulados con fines docentes, diseño observacional transversal) para responder tres preguntas de investigación:

1. ¿Existe asociación entre el nivel de actividad física y la calidad del sueño? (prueba de chi-cuadrado)
2. ¿Existen diferencias en la glucosa en ayunas según el nivel de actividad física? (ANOVA de un factor)
3. ¿La circunferencia abdominal permite predecir la glucosa en ayunas? (regresión lineal simple)

## Contenido del repositorio

- `Data/datos_salud_actividad_fisica.csv`: base de datos original (CSV).
- `Data/datos_salud_actividad_fisica.xlsx`: base de datos original con su diccionario de variables.
- `analisis_actividad_fisica.qmd`: documento reproducible en Quarto con todo el análisis.
- `analisis_actividad_fisica.html`: informe generado con tablas, gráficos e interpretación.

## Cómo reproducir el análisis

1. Descargar el repositorio (botón **Code → Download ZIP**) y descomprimirlo.
2. Abrir RStudio y, desde la carpeta descomprimida, abrir `analisis_actividad_fisica.qmd`.
3. Instalar los paquetes necesarios (una sola vez), ejecutando en la consola:

```r
install.packages(c("tidyverse", "gtsummary", "knitr", "rmarkdown"))
```

4. Presionar **Render** (o ejecutar `quarto::quarto_render("analisis_actividad_fisica.qmd")`). Se generará el informe HTML.

El documento lee los datos con una ruta relativa (`Data/datos_salud_actividad_fisica.csv`), por lo que debe ejecutarse desde la carpeta del repositorio.

## Requisitos

R (versión 4.1 o superior), RStudio con Quarto, y los paquetes `tidyverse`, `gtsummary`, `knitr` y `rmarkdown`.
