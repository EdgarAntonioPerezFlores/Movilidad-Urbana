# Proyecto 4: La movilidad urbana y el tráfico inteligente

[Abrir el dashboard en Vercel](https://movilidad-urbana-six.vercel.app/)

## Equipo

**Chicken Brothers**

### Integrantes

- Edgar Antonio Perez Flores
- Julio Cesar Paredes Arceo

## Descripción

Proyecto académico sobre transporte, ciudades inteligentes y sostenibilidad urbana. Se desarrolló un dashboard dinámico en React para analizar los patrones históricos de viajes de taxis amarillos de Nueva York de enero a abril de 2018. Permite explorar demanda observada, duración, distancia, tarifas y propinas registradas mediante filtros por fecha, horario y zona.

## Objetivo

Analizar los patrones históricos de movilidad de los taxis amarillos de Nueva York entre enero y abril de 2018 para identificar diferencias temporales y geográficas que apoyen la planificación del servicio de transporte.

## Dataset y alcance

**Enero a abril de 2018**, taxis amarillos de NYC TLC. El equipo sustituyó la exportación anual propuesta de NYC Open Data (`t29m-gskq`) por cuatro archivos mensuales oficiales `yellow_tripdata_2018-MM.parquet`. No se presupone equivalencia registro a registro entre ambas publicaciones.

Según las verificaciones aportadas desde Codespaces, se importaron **35,991,011 filas**, y la API mostró **35,990,259 viajes** con los filtros de la comprobación anterior. Estas cifras son evidencias de esa ejecución, no una nueva medición desde este repositorio. Los KPIs se calculan dinámicamente con el periodo y filtros.

Fuente: https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page

## Estado del proyecto: Fase 4 completada

Las **cuatro fases del proyecto están documentadas**. La Fase 3 implementó el dashboard y la **Fase 4 evaluó su usabilidad con cinco participantes** mediante un formulario de Google. El informe final está fechado el **26 de noviembre de 2026** y recoge respuestas recibidas el 25 de noviembre.

- **Fase 1:** análisis y delimitación del problema.
- **Fase 2:** diseño, cuadrícula y wireframe.
- **Fase 3:** implementación en React, API Node.js/Express y PostgreSQL; pruebas del dashboard.
- **Fase 4:** evaluación de usabilidad, análisis de respuestas y recomendaciones de mejora.

### Resultados principales de la Fase 4

Se recogieron **cinco respuestas de estudiantes de 21 a 26 años**, con diez afirmaciones puntuadas de 1 a 5 y cinco preguntas abiertas. Los resultados son descriptivos de este grupo, no una validación representativa de todos los analistas o usuarios finales.

| Aspecto evaluado | Media / 5 |
| --- | ---: |
| Identificación del indicador principal (KPI) | **4,6** |
| Organización de la información | **4,4** |
| Interactividad de filtros y botones | **4,2** |
| Comprensión general del dashboard | **4,0** |
| Satisfacción general | **3,8** |
| Utilidad de los colores | **3,0** |

El KPI principal fue el elemento mejor valorado. La principal oportunidad de mejora está en **colores y contraste**; cuatro de las cinco personas propusieron ajustes a la paleta. También se recomendaron mejoras de legibilidad, visibilidad de la agrupación horaria, tamaño del mapa y claridad de los conteos válidos asociados a las métricas. **Estas son recomendaciones derivadas de la evaluación; no se presentan como cambios ya implementados.**

**Entregables de evaluación:**

- [Informe final de Fase 4 (Markdown)](docs/Fase_4_Informe_de_evaluacion.md) · [PDF](docs/Fase_4_Informe_de_evaluacion.pdf)
- [Guía y enlaces para la evaluación (Markdown)](docs/Fase_4_Enlaces_de_evaluacion.md) · [PDF](docs/Fase_4_Enlaces_de_evaluacion.pdf)
- [Formulario de usabilidad](https://docs.google.com/forms/d/e/1FAIpQLSeF_ntNPLcCcXEOLbV2O6e-yxdOhMMuyzSO0q47Kv_Phj6TJg/viewform)

**Verificación técnica:** `npm test`, `npm run build` y `npm run verify:dashboard` con la API y PostgreSQL encendidos en Codespaces.

## Implementación

- **Frontend:** React + Vite, paleta oscura y gráficos Recharts.
- **API:** Node + Express, consultas agregadas y filtros validados.
- **Base de datos:** PostgreSQL; conexión privada mediante `DATABASE_URL`.
- **Desarrollo remoto:** configuración de GitHub Codespaces incluida.
- **Comprobaciones:** `npm test` y `npm run build`.

Consulta la [guía para conectar React y PostgreSQL en la nube](docs/Conexion_React_PostgreSQL.md). La aplicación distingue errores, ausencia de datos y cargas parciales.

## Indicadores y visualizaciones

- Cantidad de viajes por fecha, hora y zona.
- Duración y distancia promedio.
- Tarifa por milla: suma de tarifas / suma de distancias del mismo conjunto válido.
- Propina registrada promedio en pagos con tarjeta, por zona o tipo de día.
- Comparaciones de duración, distancia y propinas por tipo de día, y tarifas por zona.

Se implementan la serie temporal, el mapa por zonas y las barras comparativas definidos en la Fase 2. Histogramas y boxplots eran sugerencias iniciales; no forman parte del wireframe seleccionado. La cantidad de viajes representa demanda observada, no una medición directa de congestión. Las propinas en efectivo no están incluidas en el campo de propinas de TLC.

## Trabajo en la nube

En Codespaces procesamos los cuatro archivos mensuales en PostgreSQL. Alojar una segunda copia de los casi 36 millones de registros y sus índices habría requerido almacenamiento adicional. Para publicar el dashboard en Vercel exportamos resúmenes por hora y zona en cuatro archivos CSV, junto con el catálogo de zonas y los datos de cobertura.

La rama `vercel` sirve esos archivos y la aplicación React. Al cambiar un filtro, el navegador calcula los indicadores con las sumas y conteos exportados. Así, el sitio público funciona incluso cuando el Codespace está apagado.

## Documentación

- Fase 1: [Análisis en Markdown](docs/Fase_1_Chicken_Brothers.md).
- Fase 2: [Diseño en Markdown](docs/Fase_2_Diseno_Dashboard.md).
- Fase 3: [Implementación en Markdown](docs/Fase_3_Implementacion.md).
- Fase 4: [Informe final de evaluación en Markdown](docs/Fase_4_Informe_de_evaluacion.md).

- [Documento de justificación de la Fase 1](docs/Fase_1_Chicken_Brothers.pdf)

- [Reporte de diseño de la Fase 2](docs/Fase_2_Diseno_Dashboard.pdf)
- [Reporte de implementación de la Fase 3](docs/Fase_3_Implementacion.pdf)
- [Informe final de evaluación de la Fase 4](docs/Fase_4_Informe_de_evaluacion.pdf)
- [Guía de evaluación de la Fase 4](docs/Fase_4_Enlaces_de_evaluacion.md) · [PDF](docs/Fase_4_Enlaces_de_evaluacion.pdf)
- [Wireframe](design/Wireframe.png)
- [Cuadrícula](design/Cuadricula.png)

## Mejoras propuestas tras la evaluación

A partir de los resultados de la Fase 4, se propone revisar la paleta y el contraste, mejorar la legibilidad de textos y notas técnicas, hacer más evidente la agrupación por hora y estudiar ajustes al mapa y las etiquetas de los indicadores. Estas mejoras quedan **pendientes de implementación y de una segunda evaluación**, idealmente con analistas y planificadores de movilidad.
