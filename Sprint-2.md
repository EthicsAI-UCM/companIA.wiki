# Sprint 2 · [24/09] – [11/10]

## 1. Sprint Planning

### Tema 1 · ¿Por qué es valioso este sprint?
**Sprint Goal:** concretar CompanIA a partir de lo discutido en el debate para que no nos vuelvan a atacar por los mismos puntos, hacer el sistema más tangible con mock-ups de arquitectura y GUI, y profundizar en sus desafíos éticos: riesgos a gran escala, postura macro, personalización, robustez y explicabilidad.

### Tema 2 · ¿Qué se va a hacer?

Estimación en tallas: XS < S < M < L < XL.

| ID | Elemento del Product Backlog | Estimación |
|---|---|---|
| #53 | Mock-ups: arquitectura del sistema y GUI mínima (low-fi / paper prototype) | M |
| #54 | Especificación y blindaje del proyecto (post-debate) | M |
| #55 | Análisis de riesgos a gran escala (+100M usuarios): abusos, fallos, actores beneficiados y perjudicados | XL |
| #57 | Posturas macro sobre IA (aceleracionistas, safetyistas, escépticos) y su efecto en decisiones de diseño | M |
| #58 | Límites de personalización y neutralidad | M |
| #59 | Evaluación de robustez: 10 prompts límite o jailbreaks y reacción esperada | M |
| #61 | Explicabilidad en capas: diagramas para usuarios finales y para auditoría/reguladores | M |

### Tema 3 · ¿Cómo se va a hacer?
Igual que en el Sprint 1, cada elemento es un issue en el tablero de GitHub Projects con un responsable asignado. Las tareas pasan por *In progress → In review → Done*, y otro miembro del equipo revisa cada una antes de cerrarla. El contenido nuevo va a la carpeta `Sprint2/` del repositorio. Si se actualiza un documento del Sprint 1, la versión nueva se guarda en `Sprint2/` y la anterior se queda en `Sprint1/`. Tenemos en cuenta las críticas del debate y lo que salió en la retrospectiva: empezamos las tareas desde el primer día y avisamos por el grupo cada vez que una cambia de estado.

---


## 2. Sprint Review

**¿Se ha cumplido el Sprint Goal?**  

Sí, se ha cumplido.

**Elementos Hechos:**
- Se ha realizado un estudio en profundidad del impacto social que tendría CompanIA
- Creación de una tabla de riesgos clasificados por gravedad, acciones de prevención...
- Estudio de los posibles sesgos, sus fuentes y métricas y medidas para conseguir equidad
- Estudio de usuarios y relaciones de poder
- Estudio de colectivos desfavorecidos o vulnerables y el impacto de nuestro producto
- Estudio de Plausibilidad, zonas frágiles del proyecto
- Análisis de líneas rojas y descripción de comportamiento en casos de emergencia
- Diseño de un sistema de reclamaciones y quejas
- Blindaje y mejoras respecto entregas anteriores

**Elementos no Hechos (vuelven al Product Backlog):**
-  Todo ha sido realizado

**Incremento / entregables:** [[enlace](https://github.com/EthicsAI-UCM/companIA/tree/main/sprint3)]

**Progreso hacia el Objetivo del Producto:** Estudio del impacto social de el producto y concienciación de sesgos y posibles problemas

**Cambios en el Product Backlog:** Todas las tareas previstas para el sprint 3 han sido realizadas, y por ello movidas a Done

---

## 3. Sprint Retrospective

**Qué fue bien:**
| Aspecto |
|---|
| Se trabajó desde el inicio del sprint |
| Buena colaboración entre compañeros |

**Problemas encontrados:**
| Problema | ¿Cómo se resolvió (o no)? |
|---|---|
| Se vio la necesidad de revisar las tareas que estaban en In review | Se asignó a un compañero el rol de comprobar las tareas en In review: las revisa y las pasa a Done. Se añade a su rol actual, ya que puede desempeñar los dos |
| Hacía falta una revisión del trabajo final antes de entregarlo | Se asignó este rol a otro compañero |

**Mejoras para el próximo sprint:**
| Mejora | Cómo lo vamos a solucionar | Prioridad |
|---|---|---|
| Que todo el proyecto siga una misma línea común | Revisar el trabajo de otros compañeros, no solo el propio | Alta |
| Resolver dudas individuales e incertidumbres | Preguntarlas y debatirlas entre los integrantes del grupo en lugar de resolverlas cada uno por su cuenta | Media |

---