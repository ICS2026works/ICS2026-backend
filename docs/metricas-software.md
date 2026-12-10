# Métricas de software del backend

## Automatización y configuración

El workflow `build.yml` compila y ejecuta las pruebas en Windows, genera cobertura OpenCover con Coverlet.MSBuild y envía el análisis a SonarCloud. La solución usa Microsoft.Testing.Platform, por lo que `dotnet test --collect:"XPlat Code Coverage"` de VSTest no es compatible. El workflow utiliza las propiedades de MSBuild `CollectCoverage`, `CoverletOutput` y `CoverletOutputFormat`.

Los reportes se escriben en `TestResults/coverage.opencover.xml` dentro de cada proyecto de pruebas. SonarCloud los descubre con `**/TestResults/**/coverage.opencover.xml`.

El análisis estático del proyecto API habilita los analizadores de .NET en el nivel recomendado y Roslynator. Las advertencias se informan, pero no detienen la compilación (`TreatWarningsAsErrors=false`).

### Configuración necesaria en GitHub

- Crear el secret `SONAR_TOKEN` con un token de análisis de SonarCloud. No guardar el token en el repositorio.
- El workflow conserva la organización `iycs-2026` y la clave de proyecto `IyCS-2026_ICS2026backend` que estaban configuradas previamente.
- Los eventos `push` y `pull_request` ejecutan el análisis para `main` y `development`. Los PR desde forks no reciben secrets; el análisis necesita ejecutarse en una rama con acceso al secret.

## Métricas del producto

La mantenibilidad se analiza con las subcaracterísticas de ISO/IEC 25010: modularidad, reutilización, analizabilidad, modificabilidad y testeabilidad. Para relacionarlas con ISO/IEC 9126, cambiabilidad y estabilidad se interpretan dentro de modificabilidad y modularidad, respectivamente.

Se observan ambas medidas de complejidad:

- **Complejidad ciclomática (McCabe):** estima caminos de ejecución y esfuerzo de pruebas. Umbral del TP: `<= 10` por método.
- **Complejidad cognitiva (SonarCloud):** estima el esfuerzo mental para comprender el flujo y mantenerlo.

Coverlet informa cobertura de líneas y ramas. SonarCloud combina líneas y condiciones: `Coverage = (líneas cubiertas + condiciones cubiertas) / (líneas totales + condiciones totales)`. Por eso su porcentaje puede diferir del porcentaje de líneas de Coverlet. Meta del TP para servicios críticos: cobertura `>= 70%`.

SonarCloud también informa code smells y deuda técnica mediante su modelo de remediación. El tiempo estimado es una aproximación basada en reglas, no una medición de horas reales del equipo.

## Matriz GQM aplicada

| Nivel | Definición |
|---|---|
| Meta | Mejorar mantenibilidad y testeabilidad del backend .NET. |
| Objeto y contexto | Código fuente de la Web API del e-commerce existente. |
| Punto de vista | Desarrolladores y responsables de calidad. |
| Q1 | ¿Qué controladores o servicios tienen complejidad lógica que dificulta su mantenimiento? |
| M1 | Complejidad ciclomática y cognitiva por método; objetivo de complejidad ciclomática `<= 10`. |
| Q2 | ¿En qué medida el código crítico está respaldado por pruebas automatizadas? |
| M2 | Cobertura de líneas y ramas de los servicios críticos; objetivo `>= 70%`. |

## Métricas de proceso del tablero

Estas métricas requieren el historial de actividad de Trello; no se pueden calcular desde el código del repositorio. Registrar las fechas y los Story Points de cada sprint.

| Métrica | Cálculo | Interpretación |
|---|---|---|
| Velocidad por sprint | Suma de Story Points de tarjetas que llegaron a Done cumpliendo la Definition of Done. | Capacidad de entrega. Comparar sprints; una variabilidad menor al 15% indica mayor estabilidad. |
| Ratio de cumplimiento | `(SP hechos / SP comprometidos en To Do) * 100`. | Porcentaje del compromiso del sprint completado. |
| Lead time medio del tablero | Por tarjeta: `fecha en Done - fecha de creación en Backlog`; promedio: `suma de lead times / cantidad de tarjetas`. | Tiempo desde que surge la necesidad hasta su finalización. |
| Tiempo en Review y QA | `fecha de salida de QA - fecha de entrada a Code Review`. Ratio: `(tiempo en Review y QA / Cycle Time) * 100`. | Si supera el 40%, revisar cuellos de botella de revisión o QA. |

Usar la actividad de cada tarjeta para recuperar las marcas de tiempo de los cambios de lista. El lead time del tablero no es el Change Lead Time de DORA.

## Métricas DORA desde GitHub Actions

Calcular estas métricas a partir de ejecuciones exitosas de despliegue y de los commits/PR asociados. Un workflow de build o análisis no cuenta como despliegue.

| Métrica | Cálculo |
|---|---|
| Deployment Frequency | Despliegues exitosos a producción en el período / semanas del período. Reportar cuántos despliegues exitosos hubo y el período observado. |
| Change Lead Time | Despliegue exitoso menos timestamp del primer commit del PR; reportar la mediana de los cambios. |
| Time to Restore Service (MTTR) | Timestamp de recuperación exitosa menos timestamp de la falla original. |

Las categorías de desempeño deben informarse junto con el período y el tamaño de la muestra. Si no existen despliegues registrados, indicar que no hay datos; no usar ejecuciones de CI como sustituto.

## Plan de mejora continua (PDCA)

Después del primer análisis de SonarCloud, seleccionar los tres componentes con peores resultados. No completar valores antes de contar con mediciones reales.

| Componente/método | Métrica y valor observado | Code smell / riesgo | Refactorización propuesta | Esfuerzo (h o SP) |
|---|---|---|---|---|
| Pendiente de análisis | Pendiente | Pendiente | Pendiente | Pendiente |
| Pendiente de análisis | Pendiente | Pendiente | Pendiente | Pendiente |
| Pendiente de análisis | Pendiente | Pendiente | Pendiente | Pendiente |

- **Plan:** priorizar los tres hallazgos por impacto y riesgo de regresión.
- **Do:** refactorizar con pruebas de regresión; considerar extracción de métodos, reducción de anidamiento, Strategy/polimorfismo o desacoplamiento por inyección de dependencias cuando corresponda.
- **Check:** volver a medir complejidad, cobertura y code smells en SonarCloud.
- **Act:** conservar las mejoras efectivas y ajustar el plan según los resultados.
