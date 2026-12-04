<div align="center">

**Instituto Tecnológico de Costa Rica**  
Escuela de Ingeniería en Computación  
IC8060 – Recuperación de Información Textual  
II Semestre, 2026

# The Prem Archive
### Sistema de Recuperación de Información sobre la Premier League
**Proyecto 3 – Búsqueda y evaluación**

<img src="../../imagenes/logo.png" alt="Logo The Prem Archive" width="160">

**Profesor:** Aurelio Sanabria Rodríguez

**Integrantes:**  
Daniel de Jesús Alemán Ruiz – 2023051957  
Sebastián Rodríguez Sánchez – 2023074446

**Fecha de entrega:** Diciembre, 2026

</div>

---

## 1. Introducción

Con la colección del Proyecto 1 y los índices del Proyecto 2 construimos **The Prem Archive**, una aplicación web para buscar noticias, resultados y fichajes del fútbol inglés entre **1 010 827 páginas**. Tiene tres partes, como pide el enunciado:

1. **Búsqueda**, que enlaza a las páginas originales y ofrece búsqueda avanzada por sitio y por fecha.
2. **Evaluación**, un modo aparte donde la persona usuaria marca qué resultados le sirven.
3. **Métricas**, con números y gráficos de la calidad de las búsquedas.

Es un programa independiente de la araña y del indexador. Solo lee lo que ellos dejaron: la base de la araña (`data/crawl.db`), los textos (`repo/`) y los índices ya construidos.

![Arquitectura de la aplicación](../../imagenes/p3_arquitectura.png)

*Figura 1. La interfaz en React habla con un servidor en Flask, que consulta el servicio de Lucene y la base de la araña.*

---

## 2. Decisiones principales

- **Índice base: Lucene con la política C.** En la evaluación del Proyecto 2 (12 consultas, 427 juicios) fue la mejor configuración: P@10 de **0.633**, MAP de **0.543** y nDCG@10 de **0.667**. El mejor índice propio (política B) llegó a P@10 de 0.525 y MAP de 0.474.
- **Un servicio de búsqueda en Java.** Lucene corre como un servicio local (solo responde en `127.0.0.1`) que mantiene el índice abierto, así cada búsqueda no paga el costo de abrirlo. Con el uso de prueba, la mitad de las búsquedas respondió en menos de **40 ms** y el 95 % en menos de **260 ms**.
- **Dos modos.** `python -m web_app` es el modo público: solo Lucene con la política C y sin datos técnicos. `python -m web_app --dev` muestra los dos motores, las seis políticas y los puntajes, para comparar. Así las personas evaluadoras no ven puntajes que puedan influir en su juicio.
- **Evaluación por *pooling*.** Se juzgan los primeros resultados de cada consulta, que es lo que la persona realmente ve (Manning, Raghavan y Schütze, 2008). Cada juicio guarda la consulta, el documento, el motor, la política, la posición y quién evaluó.
- **Sin cuentas.** Para evaluar solo se pide un nombre. Las búsquedas se agrupan con una cookie anónima, y la exportación de datos en bruto solo funciona desde la propia máquina.

---

## 3. Interfaz de búsqueda

![Página de búsqueda](../../imagenes/p3_busqueda.png)

*Figura 2. Resultados con título, sitio, fecha y un fragmento del texto.*

- Cada resultado abre la **página original**, no el archivo de texto.
- El fragmento se toma de la zona del texto donde aparecen **más palabras distintas** de la búsqueda. Al principio salían menús de los sitios: `news` coincidía con *Newsletter* en casi todas las páginas.
- **Búsqueda avanzada:** filtro por sitio, por rango de fechas (con atajos de último año y último mes) y tres órdenes:
  - **Relevance:** el puntaje TF-IDF de siempre.
  - **Newest:** primero lo más reciente.
  - **Fresh:** relevancia multiplicada por un factor que baja a la mitad cada 180 días, inspirado en los modelos de recencia de Li y Croft (2003).
- El **72.9 %** de las páginas indexadas tiene fecha de publicación, entre febrero de 2000 y septiembre de 2026. Las páginas sin fecha se ocultan mientras hay un filtro de fecha, y la interfaz dice cuántas quedaron fuera.

---

## 4. Interfaz de evaluación

![Página de evaluación](../../imagenes/p3_evaluacion.png)

*Figura 3. Cada resultado se marca como relevante (verde), no relevante (rojo) o no estoy seguro (gris).*

- Se puede evaluar una de las **consultas de prueba** o una búsqueda propia.
- Se califica con clics o con el teclado (`1`, `2`, `3`). Después de cada juicio el foco pasa solo al siguiente resultado sin calificar, y los ya calificados se ven más tenues.
- Los juicios se guardan al instante en SQLite (`web_app/datos/uso.db`), y también cada búsqueda con sus filtros, el total de resultados y el tiempo de respuesta.

---

## 5. Interfaz de métricas

![Página de métricas](../../imagenes/p3_metricas.png)

*Figura 4. Métricas por configuración, en números y gráficos.*

Usamos cinco métricas (el enunciado pide al menos tres), todas descritas en Manning, Raghavan y Schütze (2008):

| Métrica | Qué responde |
|---|---|
| **P@5 y P@10** | De los primeros 5 o 10 resultados, ¿cuántos sirven? |
| **MRR** | ¿Qué tan arriba aparece el primer resultado útil? |
| **MAP** | ¿Los resultados útiles salen arriba en general, no solo el primero? |
| **nDCG@10** | Igual que MAP, pero castiga más un buen resultado en el puesto 9 que en el 2. |

Las métricas parten de los 427 juicios del Proyecto 2 y suman los juicios nuevos que llegan desde la aplicación.

---

## 6. Estadísticas de uso

Los datos salen de la base de uso de la aplicación (`web_app/datos/uso.db`, también disponible en `GET /api/usage`). Corresponden a la prueba del **22 y 23 de noviembre de 2026**, en modo público (Lucene, política C). **Todas las sesiones fueron del propio grupo:** "Daniel", "Juan" y "Guest 831" son usuarios de prueba que creamos los dos integrantes para revisar la aplicación de punta a punta. No hubo evaluadores externos.

| Dato | Valor |
|---|---|
| Sesiones de búsqueda | 4 |
| Nombres de evaluador usados | 3 (todos del grupo) |
| Búsquedas totales | 42 (37 el 22 de noviembre y 5 el 23) |
| Consultas distintas | 10 |
| Juicios totales | 21: 15 relevantes (71 %), 5 no relevantes (24 %) y 1 "no estoy seguro" (5 %) |
| Búsquedas sin resultados | 0 |
| Búsquedas con filtro de sitio / de fecha | 0 / 1 |
| Orden usado | Relevance 36 (86 %), Newest 6 (14 %), Fresh 0 |
| Tiempo de respuesta | mediana de 40 ms, percentil 95 de 258 ms, máximo de 324 ms |

**Consultas más repetidas:** `haaland goals` (29), `emre can` (3, más 1 como `emre+can` y 1 como `emre`), `noni madueke` (2), `ozil` (2), y una vez cada una `goal`, `arsenal transfer news`, `marcus rashford` y `man city vs man utd`.

**Juicios por consulta:**

| Consulta | Evaluadores | Juicios | Relevantes | P@10 |
|---|---|---|---|---|
| `haaland goals` (q01) | 2 | 11 | 11 | 1.0 |
| `man city vs man utd` (q03) | 1 | 10 | 4 | 0.4 |

**Cómo leer estos datos:**

- La muestra es pequeña y no representa a usuarios reales: sirve para mostrar que la aplicación registra el uso y calcula las estadísticas, no para sacar conclusiones sobre cómo busca la gente. `haaland goals` aparece 29 veces porque fue la consulta que usamos para probar.
- Los juicios nuevos cubren solo 2 de las 12 consultas de prueba, y todos los documentos que se juzgaron ya estaban en el *pool* del Proyecto 2. Por eso las métricas finales de Lucene C no cambian: P@10 de 0.633, MAP de 0.543 y nDCG@10 de 0.667 sobre 427 juicios.
- Calcular las métricas solo con los juicios nuevos daría números artificialmente bajos (P@10 de 0.117), porque 10 de las 12 consultas quedan sin ningún resultado juzgado. Por eso la página de métricas suma los juicios nuevos a los del Proyecto 2 en vez de reemplazarlos.

**Limitación y trabajo a futuro.** La aplicación la probamos solo nosotros dos, y lo reconocemos como una limitación de estas estadísticas. Para que otras personas puedan usarla sin instalar nada, dejamos preparado un túnel (zrok, corriendo en Docker) que publica la aplicación en una dirección fija, `premarchive.shares.zrok.io`, y que se enciende y se apaga cuando se necesite. Como la aplicación guarda cada búsqueda y cada juicio, basta con abrir el túnel para que el uso de otras personas aparezca en estas estadísticas y en la página de métricas. A más largo plazo, la aplicación podría desplegarse en un servicio en la nube (por ejemplo AWS), para que esté disponible siempre sin depender de que la computadora del grupo esté encendida. Eso implica subir los índices (unos 3.3 GB para Lucene) y usar un servidor de producción en lugar del servidor de desarrollo de Flask.

---

## 7. Conclusiones

**Sobre la calidad de la búsqueda**

1. **Lucene con la política C fue la mejor configuración** en P@10 (0.633), MAP (0.543) y nDCG@10 (0.667). Por eso es la única que ve el público.
2. **Lucene superó al índice propio en MAP con las seis políticas.** La diferencia más grande fue con la política C: 0.543 contra 0.400. Los dos guardan las mismas palabras y frecuencias, así que la diferencia viene de cómo cada uno pondera y normaliza el puntaje.
3. **La normalización ayuda.** Pasar de la política A (sin procesar) a la C subió el MAP de Lucene de 0.389 a 0.543, un 40 % más.
4. **Las *stopwords* son lo que más pesa por sí solo.** La política D, que solo las quita, subió el MAP de Lucene de 0.389 a 0.491.
5. **El *stemming* de Porter (E) puso el primer resultado útil más arriba** (MRR de 0.875, el más alto), pero los lemas (C) dieron mejores listas completas (MAP de 0.543 contra 0.529).
6. **La mejor política depende del motor.** En el índice propio, C fue peor que B (MAP de 0.400 contra 0.474), porque los lemas subieron páginas muy cortas.
7. **Las métricas con 12 consultas son orientativas.** Una sola consulta difícil mueve el promedio varias centésimas, así que no conviene sacar conclusiones de diferencias pequeñas.

**Sobre el modelo vectorial**

8. **El modelo es de bolsa de palabras.** `Emre Can` se busca como `emre` y `can` por separado. Funciona porque `emre` es rara y pesa mucho más, pero un texto con "Emre" en un lado y "can" como verbo en otro también coincide.
9. **No hay búsqueda por frase exacta.** Lucene guarda solo documentos y frecuencias, sin posiciones, para ahorrar espacio. Fue una decisión del Proyecto 2 que se nota aquí.
10. **Sacar `can`, `will` y `may` de las *stopwords* valió la pena.** Sin ese cambio, `Emre Can` y `Will Keane` perdían el apellido o el nombre.

**Sobre la búsqueda avanzada**

11. **La fecha es la búsqueda avanzada más útil para noticias**, porque una misma consulta (`arsenal transfer news`) cambia de sentido según el año.
12. **Más de una cuarta parte de las páginas no tiene fecha** (el 27.1 %). Filtrar por fecha las deja fuera, y por eso la interfaz dice cuántas se ocultaron.
13. **"Newest" y "Fresh" responden a necesidades distintas.** Newest sirve para "lo último sobre X", aunque sea poco relevante. Fresh mantiene la relevancia y solo desempata a favor de lo reciente.
14. **Leer las fechas fue más difícil de lo esperado.** Los sitios usan formatos distintos (`2026-09-21T18:15`, `Monday 21st September 2026`, `2/4/2016`), y al principio una fecha ISO se leía con día y mes invertidos.

**Sobre la evaluación y la aplicación**

15. **Conseguir evaluadores es lo más difícil**, como advertía el enunciado. Por eso la evaluación se hizo rápida: un nombre, tres botones de colores y atajos de teclado.
16. **Ocultar los puntajes al público reduce el sesgo.** Ver "score 0.84" puede empujar a marcar un resultado como relevante.
17. **Un buen fragmento importa tanto como el ranking**, porque la persona decide si abrir una página leyendo solo ese texto.
18. **Mantener el índice abierto en un servicio hace la búsqueda casi instantánea:** 40 ms de mediana en la prueba piloto.
19. **Separar la interfaz de la lógica facilitó el trabajo en pareja.** La interfaz se hizo contra un contrato de API (`interfaz/API.md`) y el servidor se escribió aparte.
20. **Abrir la aplicación a otras personas no exige un servidor en la nube.** Un túnel hacia la computadora donde ya están los 3.3 GB de índices permite publicarla sin mover los datos. Un servicio en la nube queda como mejora a futuro, para tenerla disponible todo el tiempo.

**Sobre las pruebas de uso**

21. **Al probar libremente, buscamos sobre todo nombres de jugadores** (`emre can`, `noni madueke`, `ozil`, `marcus rashford`). Es donde más se nota el modelo de bolsa de palabras, así que unir nombres de jugadores en un solo término, como ya hacemos con los clubes, sería la mejora más útil.
22. **Una consulta escrita como en una URL** (`emre+can`) también devolvió resultados, porque el analizador corta las palabras en los signos. La aplicación tolera entradas que no son texto limpio.
23. **Ninguna de las 42 búsquedas quedó vacía.** Con más de un millón de páginas y consultas cortas, el problema no es encontrar algo sino ordenar bien lo que aparece.
24. **Incluso nosotros usamos poco la búsqueda avanzada** (1 búsqueda con filtro de fecha, ninguna con filtro de sitio y ninguna con Fresh). El orden por relevancia es el que se usa casi siempre, así que la calidad del ranking por defecto es lo que más importa.
25. **La dificultad depende mucho de la consulta.** En nuestras pruebas, `haaland goals` tuvo 11 de 11 resultados relevantes y `man city vs man utd` 4 de 10. Una consulta sobre un partido concreto es más difícil que una sobre un jugador.
26. **La aplicación solo la probamos nosotros dos**, y lo reconocemos como una limitación. El túnel ya está listo para que otras personas la usen, y las métricas se apoyan mientras tanto en los juicios acumulados.
27. **Con pocos evaluadores, conviene acumular juicios en vez de empezar de cero.** Con solo los 21 juicios nuevos, las métricas no serían confiables. Sumarlos a los 427 del Proyecto 2 da números estables.

---

## Referencias

- Li, X. y Croft, W. B. (2003). Time-based language models. *Proceedings of the 12th International Conference on Information and Knowledge Management (CIKM)*, 469–475.
- Manning, C. D., Raghavan, P. y Schütze, H. (2008). *Introduction to Information Retrieval*. Cambridge University Press.
