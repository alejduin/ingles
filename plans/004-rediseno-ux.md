# 004 — Auditoría de diseño y UX/UI, y plan de rediseño

Auditoría hecha con `redesign-existing-projects` (carril 2) sobre el commit `ef57daf`,
más capturas reales en Chromium a 1280×800 y 390×844 de las seis páginas visibles.
**Solo lectura: aquí no se aplica nada.** El movimiento queda fuera a propósito (ver §6).

Objetivo que guía cada decisión: **un niño de 9 años abre la web, sabe qué tiene que
estudiar para su próximo examen, practica 5–10 minutos y sale sabiendo qué palabras
le cuestan.** Hoy la página no hace ninguna de las tres cosas bien.

Filtros que se respetan (CLAUDE.md): sin build ni frameworks, Tailwind por CDN, un
HTML autocontenido por página, el menú sale de `units.json`, y la estética sigue
siendo para niños. "Moderno" aquí no quiere decir sobrio ni editorial. Quiere decir
**con identidad propia y no de plantilla**.

---

## 0. Ya hecho en esta sesión

- **Adivinanzas oculta.** `index.html` filtra `CATEGORIAS_OCULTAS = ['adivinanzas']`
  antes de pintar el menú. Desaparecen el filtro y sus 4 tarjetas, y el menú queda en 13 juegos.
  Va en el HTML y no en `units.json` porque el bot de n8n reescribe ese archivo
  al publicar. `trivia.html` y los `riddles-NN.json` siguen existiendo; para devolverlas
  basta con quitar el id.
  Pendiente: el bot **sigue generando** `riddles-NN.json` en cada publicación. Es
  inofensivo porque no se ven, pero cuesta tokens de extracción. Se apaga en
  `publicar-unidad` cuando se decida su futuro.
- **Premio de IA eliminado (J3 resuelto).** Se quitaron el "cuento mágico", la
  función `generateGeminiStory` y la llamada a Gemini de las tres trivias. En su
  lugar, al terminar cae **confeti con estrellas** durante unos 2–3 s, hecho con la
  skill `animate` (carril 1). Son 48 piezas animadas con WAAPI que solo mueven
  `transform` y `opacity`, caen a velocidad constante y se borran al acabar. Con
  `prefers-reduced-motion` no cae nada: aparecen 8 estrellas quietas solo con un
  fundido. Está verificado en Chromium en las tres páginas, con y sin movimiento
  reducido.
- **Parejas eliminado.** Se borró `pares-de-palabras.html` y se quitó del menú,
  del README y del verificador. Se descarta porque en el móvil no funciona (72
  cartas, 24 filas de scroll). El emparejamiento se rediseñará de otra forma (§5,
  fase 3.6). El archivo sigue en el historial de git si hace falta consultarlo.
  El menú queda en 12 juegos y desaparece el filtro "Juego".
- **Fase 1 completa (J1, J2, J8).** Se aplicó igual en las tres trivias
  (`vocabulario-unidad`, `triviaScience` y `vocabulario-science`):
  - **Botón "← Menú"** en las cinco páginas de juego, con 48 px de alto. Va al
    principio de la cabecera en lugar de flotar fijo, para no tapar el título en el
    móvil. El modal final también lleva "← Volver al menú".
  - **Puntuación honesta.** Solo suma el acierto al primer intento. La barra de
    progreso mide las preguntas hechas, no los aciertos.
  - **Opción descartada.** Tras fallar, esa opción se queda tachada y desactivada.
    Escuchar otra vez la palabra no la reactiva.
  - **Respuesta revelada.** Al segundo fallo, la correcta se marca en verde (solo
    color, sin movimiento) y la instrucción dice "Es la verde 👉 tócala para seguir".
  - **Resumen y repaso.** El modal final dice "Acertaste X de N a la primera". Si
    hubo fallos, lista las palabras (icono, inglés y español) con el botón "Repasar
    las K", que lanza una ronda solo con ellas. En ese caso "Jugar de nuevo" pasa a
    secundario. Con todo acertado, sale "¡Excelente!" sin lista.
  - **Arreglos menores.** El botón correcto ya no se apaga al 40 % tras acertar. El
    título del modal ya no se sale de la tarjeta en 390 px. Las dos páginas de
    Science también descartan los distractores con la misma traducción.
  - **Verificado en Chromium** con una partida simulada en las tres trivias (acierto,
    fallo y doble fallo, resumen, repaso y reinicio), además del verificador del
    repo.

---

## 1. Veredicto

La página parece una plantilla porque **lo es en tres capas**:

1. **Superficie.** El fondo es `linear-gradient(135deg, #667eea, #764ba2)`, el degradado
   morado-azul por defecto de mil plantillas y la "huella de IA" número uno de la
   skill. Encima van 13 tarjetas idénticas en 3 columnas, todo centrado, cada una con
   emoji, título de color, descripción, pastilla y contador. Lo único que cambia entre
   tarjetas es el emoji, y 7 de las 13 llevan el mismo 🎯.
2. **Estructura.** El menú es un catálogo plano y no un camino. No dice qué toca
   estudiar, no recuerda qué se jugó y el orden es arbitrario: 13–14, 5, 5, 5, 1, 2,
   10, Science, Science, 11, 7, 8. El "¡Empieza aquí!" apunta a la Unidad 5, que ya
   no es la actual.
3. **Pedagogía.** Este es el problema de fondo, y ningún cambio visual lo arregla. Los
   juegos no miden ni recuerdan nada (§3).

---

## 2. Hallazgos del menú (`index.html`)

| # | Problema | Evidencia | Gravedad |
|---|---|---|---|
| M1 | Degradado morado-azul de plantilla y estrellas flotando como relleno | `index.html:26`, `.floating-shape` | Alta (identidad) |
| M2 | Rejilla de 3 columnas iguales con tarjetas indistinguibles; 7 de 13 usan 🎯 | captura de escritorio | Alta |
| M3 | Orden arbitrario y sin agrupar por unidad; el examen próximo no se distingue del resto | `units.json` en orden de inserción | Alta |
| M4 | "Escucha → Aprende → Juega" parecen botones pero son `<div>` sin acción. Ocupan el primer pantallazo para nada. | `index.html:430-434` | Media |
| M5 | Los filtros mezclan **tipo** de juego (Trivia, Juego, Vocabulario) con **materia** (Ciencia). "Juego" no dice nada: todo es un juego. | barra de filtros | Media |
| M6 | En el móvil: 13 tarjetas apiladas = **4.371 px de scroll** para encontrar una | captura de 390 px | Alta |
| M7 | Los textos mezclan idiomas y estilos: "Unit 5" / "Unidades 13–14", descripciones del bot en minúscula ("adjetivos, colores, animales."), "Flashcards" | `units.json` | Media |
| M8 | La pastilla de categoría repite lo que ya dice el filtro, y el contador "52 palabras" no ayuda a un niño | cada tarjeta | Baja |
| M9 | El pie de página habla al desarrollador: "Abre cualquier juego… directamente desde los archivos" | `index.html:462` | Baja |
| M10 | Los emoji dependen del sistema: 🃏 sale como un contorno negro en Linux/Windows y la marca cambia según el dispositivo | captura, filtro "Juego" | Media |
| M11 | No hay progreso visible: ni estrellas, ni "jugado", ni "sigue aquí" | — | Alta |
| M12 | No hay favicon | `<head>` | Baja |

## 3. Hallazgos de los juegos

### Trivia (`vocabulario-unidad.html`, y sus copias `triviaScience.html` y `vocabulario-science.html`)

| # | Problema | Evidencia | Gravedad |
|---|---|---|---|
| J1 | ~~No hay forma de volver al menú.~~ **Resuelto** en la fase 1 (§0). | — | Hecho |
| J2 | ~~La puntuación no mide nada.~~ **Resuelto:** solo cuenta el primer intento, y hay resumen y repaso (§0). | — | Hecho |
| J3 | ~~**El premio final está roto.**~~ **Resuelto:** se quitó el cuento de IA y ahora cae confeti (§0). | — | Hecho |
| J4 | Sesiones de 52 a 89 preguntas seguidas, sin pausas ni guardado. A los 9 años la atención sostenida ronda los 10 minutos. | `initGame` usa toda la lista | Alta |
| J5 | Solo hay una dirección (inglés → español) y solo se **reconoce**. El examen pide **escribir** las palabras (los workbooks se rellenan a mano). | — | Alta |
| J6 | Las opciones bloqueadas hasta escuchar se ven grises, como si estuvieran rotas. El texto que lo explica es diminuto y gris. | captura | Media |
| J7 | Los distractores son aleatorios de toda la lista: "axe" frente a "rápido" se resuelve sin saber la palabra. Si fueran de la misma categoría ("axe" frente a "cuña" y "martillo"), la pregunta obligaría a saberla. | `generateOptions` | Media |
| J8 | ~~No se muestra la respuesta correcta.~~ **Resuelto:** se revela en verde al segundo fallo (§0). | — | Hecho |
| J9 | El audio depende de `translate.google.com/translate_tts` con `client=tw-ob`, un endpoint no oficial. Puede dejar de funcionar sin aviso. | línea ~505 | Media |
| J10 | En escritorio la tarjeta y las opciones flotan en mitad de una pantalla vacía. La cabecera ocupa el 25 % de la pantalla y repite el título. | captura de 1280 | Baja |
| J11 | `vocabulario-science.html` y `triviaScience.html` son **el mismo juego** (los dos dicen "¡Misión Trivia!") con datos dentro del HTML. Son tres copias del motor que hay que mantener a mano. | capturas | Media (deuda) |

### Parejas — eliminado

Se borró (§0). Lo que fallaba sirve de requisito para el sustituto (fase 3.6):

- Ponía **72 cartas boca arriba a la vez**. En el móvil eran 24 filas y había que
  buscar la pareja haciendo scroll, recordando lo que ya había salido de pantalla.
- El texto era de 12–13 px y las traducciones se cortaban ("verde, negro, rojo…").
- Solo traía la Unidad 5, con los datos dentro del HTML.

### Flashcards (`vocabulario.html`)

| # | Problema | Gravedad |
|---|---|---|
| F1 | Empieza con un gráfico de donut de categorías y un texto de adulto ("Bienvenido a tu panel interactivo de estudio"). Un niño de 9 años no necesita saber cómo se reparte el vocabulario. | Alta |
| F2 | Solo trae la Unidad 5, con datos dentro del HTML | Media |

---

## 4. Dirección visual propuesta: "cuaderno de explorador"

Que siga siendo para niños, pero con personalidad propia y sin pinta de plantilla.

- **Fondo.** Fuera el degradado #667eea→#764ba2. En su lugar, un papel cálido
  (`#FFF8EC`) con una trama de puntos muy suave, como una libreta, y un solo color
  de marca intenso: un azul tinta o un naranja mandarina, a decidir. Los colores
  por tipo de juego (amber, sky, green) se quedan como acentos **con significado**:
  un color = un tipo de juego, siempre.
- **Tarjetas "pegatina".** Fondo de color plano, borde de 2–3 px oscuro y una
  **sombra dura desplazada** (`box-shadow: 0 6px 0 <tono oscuro del mismo color>`),
  que al pulsar se hunde. Se nota "botón de juego" sin brillo genérico. Las sombras
  van teñidas del color de cada tarjeta, nunca negras.
- **Tipografía.** Nunito se queda para el texto. Para los títulos se añade una display
  redonda con más carácter, cargada también por `<link>`: **Baloo 2** o **Fredoka**. Se usa la
  jerarquía 500/600/800 en vez de 900 en todo, con `text-wrap: balance` en los títulos.
- **Emoji consistentes.** Se carga **Noto Color Emoji** por Google Fonts y va primero en
  `font-family` de los iconos. Así se ve igual en Windows, Linux, Android e iPad, y se
  acaban los 🃏 en contorno negro.
- **Iconos que distinguen.** Cada unidad lleva su emoji temático (⚙️ inventos, 🌻 plantas,
  🎸 música…) dentro de una baldosa de color. 🎯 deja de usarse.

## 5. Plan por fases

Cada fase se puede publicar por separado. Las fases 1 y 3 tocan el motor de juego,
que está copiado en varios HTML: **cada cambio se replica a mano** en
`vocabulario-unidad.html`, `triviaScience.html` y `vocabulario-science.html`, salvo
que antes se haga la fase 4.

### Fase 1 — Arreglar lo roto ✅ hecha (ver §0)

1. **Botón "← Menú"** fijo arriba a la izquierda en todas las páginas de juego, con un
   área táctil de 48 px o más. (J1)
2. ~~Quitar el "premio de IA".~~ **Hecho** (§0): ahora cae confeti.
3. **Puntuación honesta y repaso.** Solo cuenta el acierto al primer intento. Las
   palabras falladas se acumulan, y la pantalla final, con el confeti, dice:
   "Acertaste 41 de 52 a la primera. **Repasa estas 11**", con un botón que lanza
   una ronda solo con ellas. Al segundo fallo se marca en verde la opción correcta.
   Que el confeti sea más o menos abundante según el resultado queda para la pasada
   de carril 1. (J2, J8)

### Fase 2 — Menú nuevo (`index.html` + un campo en `units.json`)

1. **Arriba, "Mi próximo examen"**: una tarjeta grande con la fecha y los juegos del
   temario. Sale de un bloque opcional `"exam"` en `units.json`
   (`{ "title", "date", "hrefs": [...] }`). Si no hay examen, no aparece.
2. **Agrupar por unidad**, de la más reciente a la más antigua, en filas horizontales
   con scroll en el móvil. Dentro de cada unidad, los juegos se muestran como botones
   de tipo: Trivia / Tarjetas, y Emparejar cuando exista. El agrupamiento usa un campo `unit` nuevo, y
   si falta lo deduce de `words-NN` en el `href`, así que no hace falta tocar el bot
   para empezar. (M2, M3, M6)
3. **Filtros por materia** (Inglés / Ciencia), no por tipo de juego. (M5)
4. **Progreso local** en `localStorage`, envuelto en try/catch: estrellas según el % de
   aciertos a la primera, "Sigue aquí" en el último juego y una marca de
   "palabras por repasar". Es solo para este dispositivo, y basta para este uso. (M11)
5. Quitar "Escucha → Aprende → Juega", las estrellas flotantes y la línea del pie
   para el desarrollador. Añadir un favicon. (M4, M9, M12)
6. Aplicar la dirección visual de §4. (M1, M10)
7. **Bot (n8n):** que las descripciones empiecen en mayúscula y que el título use
   "Unidad N". Es un cambio en `publicar-unidad`; hay que publicarlo después de editar
   (trampa 1 de CLAUDE.md). (M7)

### Fase 3 — Juegos que enseñan

1. **Rondas de 10 palabras** con barra de progreso por ronda y pausa entre rondas.
   El avance se guarda: se puede salir y volver. (J4)
2. **Distractores de la misma categoría** cuando haya 3 o más palabras en ella. (J7)
3. **Tres modos** por unidad, desde el mismo `words-NN.json`:
   - *Reconocer*: inglés → español. Es el modo actual.
   - *Recordar*: español → inglés, con opciones en inglés.
   - *Escribir*: se ve el emoji y el español, y se teclea la palabra inglesa. Acepta
     mayúsculas y espacios, y da pistas letra a letra. Es el más cercano al examen. (J5)
4. **Audio.** Que se escuche solo al cambiar de palabra (tras la primera interacción)
   y quitar el bloqueo de opciones. Si se quiere mantener "escucha primero", que el
   botón 🔊 sea grande y explícito, y las opciones se vean activas pero tapadas, no
   grises. Usar `speechSynthesis` con voz `en-US` como primera opción y dejar el
   endpoint de Translate solo como reserva. (J6, J9)
5. En escritorio, la tarjeta y las opciones ocupan la altura útil, con la cabecera
   compacta en una sola línea. (J10)
6. **Nuevo juego de emparejar, pensado para el móvil** (sustituye a Parejas). La
   forma la decides tú; estos son los requisitos que dejó el anterior:
   - Que quepa en una pantalla de 390 px **sin scroll**: como máximo 5–6 parejas
     por ronda.
   - Que lea `?data=words-NN.json`, para que sirva para cualquier unidad publicada
     por el bot.
   - Que el texto sea de 16 px o más y que las traducciones no se corten.
   - Por ejemplo: dos columnas (inglés | español) en las que se toca una palabra de
     cada lado y se unen. Es más directo con el dedo que voltear cartas.

### Fase 4 — Consolidar (menos copias, menos deuda)

1. Pasar los datos de Science a `words-science-1.json` / `words-science-2.json` y
   **borrar** `triviaScience.html` y `vocabulario-science.html`. Así queda una sola
   copia del motor de trivia. (J11)
2. Hacer `vocabulario.html` (flashcards) reutilizable con `?data=words-NN.json`,
   igual que la trivia. Así cada unidad publicada por el bot tiene sus tarjetas sin
   tocar HTML. Hay que quitar el donut y el texto de adulto. (F1, F2)
   - Ojo: esto añade una "página reutilizable" más, y el emparejar de la fase 3.6
     sería otra. CLAUDE.md dice que las dos actuales no se fusionan; estas tampoco,
     porque cada una ejercita algo distinto.

### Fase 5 — Movimiento y verificación

- **Movimiento:** una pasada aparte con `improve-animations` (carril 1) sobre el
  resultado. Por ejemplo: la sombra de las pegatinas al pulsar, la entrada de cada
  ronda y la celebración final. No se mezcla con este plan en el mismo turno: lo
  prohíbe CLAUDE.md.
- **Verificación:** `node tools/verify-animations.mjs` y ampliar el verificador con
  cuatro comprobaciones: que cada página tiene enlace a `index.html`, que no vuelve
  ninguna llamada a `generativelanguage`, que el confeti aparece y se limpia (y en
  movimiento reducido se queda en estrellas quietas), y que en 390 px el juego de
  emparejar no hace scroll.

## 6. Qué se ignoró de la skill y por qué

- Su sección **"Motion Upgrades"** (scroll con inercia, spring en todo, revelados con el
  scroll). Contradice al carril 1, que manda sobre el movimiento.
- "Quitar exclamaciones" y "un solo acento de color". Para este público se suaviza:
  menos "¡…!" en cada frase, pero los colores por tipo de juego se quedan, porque
  significan algo.
- Enlaces legales, banner de cookies, `og:image`: no aplican a una web familiar sin
  cuentas ni rastreo.

## 7. Decisiones que necesito de ti antes de la fase 2

1. **Color de marca:** azul tinta o naranja mandarina.
2. **Fuente de títulos:** Baloo 2 (más redonda y gordita) o Fredoka (más geométrica).
3. **"Escucha primero":** ¿se mantiene la obligación de oír la palabra antes de
   responder, o el audio pasa a ser automático y opcional?
