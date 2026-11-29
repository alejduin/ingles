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
- **Fase 2 completa, salvo el bot (punto 7).** Menú nuevo en `index.html`:
  - **"Mi próximo examen"** arriba, desde el bloque `exam` de `units.json`: cuenta
    atrás ("Faltan 8 días"), fecha y los dos juegos del temario. Se oculta solo
    cuando pasa la fecha.
  - **Agrupado por unidad**, de la más reciente a la más antigua, con Science al
    final. Cada unidad es una tarjeta "pegatina" con su emoji, su tema y un botón
    por juego (🎧 Trivia en sky, 🃏 Tarjetas en amber). Los iconos y temas salen de
    un bloque `units` nuevo; una unidad que publique el bot y no esté ahí se pinta
    igual, como "Unidad N" con su descripción.
  - **Filtros por materia**: Todo / Inglés / Ciencia.
  - **Progreso local**: las trivias guardan la mejor nota a la primera y las
    palabras pendientes. El menú pinta estrellas (90 % o más, tres; 70 % o más,
    dos; si no, una), "Sigue aquí" en el último juego abierto y "N palabras por
    repasar". Con `localStorage` bloqueado todo sigue funcionando.
  - **Fuera**: las estrellas flotantes, "Escucha → Aprende → Juega", el pie para el
    desarrollador y Tailwind en el menú (ya no hacía falta). Se añadió un favicon
    en todas las páginas.
  - **Dirección visual de §4**: papel `#FFF8EC` con trama de puntos, azul tinta
    `#1E3A8A`, Baloo 2 en títulos, Noto Color Emoji, sombras duras teñidas que se
    hunden al pulsar.
  - **Desviación del plan**: en vez de filas con scroll horizontal, las unidades van
    en una columna en el móvil y en dos en escritorio. Un niño no adivina que una
    fila se desliza. La página pasa de 4.371 px a unos 3.000 px de alto en 390 px.
  - **Pendiente, punto 7**: las mayúsculas de las descripciones y el uso de "Unidad"
    ya se arreglan en el menú (capitaliza y titula a partir de la unidad), así que
    cambiar el bot ya no es urgente. Solo serviría para que los `words-NN.json`
    nuevos lleven el subtítulo bien escrito.
  - **Verificado en Chromium**: orden, examen, filtros, una partida completa que
    guarda estrellas y "Sigue aquí", y `localStorage` bloqueado; más el verificador
    del repo, incluida la guardia de regresión del hover.
- **Fase 3 completa.** Lo de la trivia, en `vocabulario-unidad.html`:
  - **Rondas de 10** con "Ronda N de M" en la cabecera, barra por ronda y una
    pantalla de pausa entre rondas ("¡Ronda 2 lista! Quedan 7 rondas"), con
    Siguiente ronda y Repasar las falladas de esa ronda. Confeti solo en rondas
    perfectas y al final.
  - **Sesión guardada** en `localStorage` por juego y modo: orden barajado, ronda y
    falladas. Al volver, el selector dice "Seguir · ronda 3 de 9" y ofrece empezar
    de cero. Se invalida si el JSON cambia de tamaño y se borra al terminar.
  - **Distractores de la misma categoría**, completando con otras si no llegan, y
    sin dos opciones con el mismo texto.
  - **Tres modos** con un selector al entrar (y `&modo=` para saltarlo):
    Reconocer, Recordar y Escribir. En Escribir se ignoran mayúsculas, espacios y
    signos, se acepta cualquier variante de `a / b`, cada 💡 Pista escribe una letra
    más (y cuenta como fallo), y al segundo fallo se enseña la palabra y hay que
    teclearla para seguir.
  - **Audio**: botón 🔊 Escuchar grande; las opciones salen **tapadas** (fondo del
    color de marca, borde discontinuo y 🔒), no grises. `speechSynthesis` con voz
    `en-US` primero, Translate solo de reserva. El "escucha primero" es solo de
    Reconocer: en Recordar y Escribir la palabra suena **al acertar**, porque antes
    daría la respuesta. Así se sigue oyendo cada palabra.
  - **Escritorio**: tarjeta y opciones ocupan la altura útil a 1280×800 sin scroll.
  - **Fase 4.1 adelantada (J11)**: Science pasa a `words-science-cuerpo.json` y
    `words-science-comida.json`. `triviaScience.html` y `vocabulario-science.html`
    no se borran: quedan como redirecciones para no romper marcadores. Queda una
    sola copia del motor.
  - **Verificado en Chromium** (390 px y 1280 px): rondas, pausa, salir y volver,
    repaso a mitad de partida, fin de partida con progreso y sesión borrada, los
    tres modos, pistas, normalización, distractores (28 de 28 de la misma
    categoría) y las redirecciones; más el verificador del repo.
  - **Unir (punto 6)**, en `emparejar.html?data=words-NN.json`: dos columnas,
    inglés | español; se toca una de cada lado. Al tocar una inglesa suena.
    Rondas de 5–6 parejas repartidas a partes iguales, sesión guardada con
    "¿Seguimos?" al volver. El menú lo añade solo junto a cada trivia (y en el
    examen) sin tocar `units.json` ni el bot. Verificado: cabe sin scroll en
    390×844 incluso con las 6 traducciones más largas de Science, texto de 18 px,
    nada cortado.
- **Fase 4 completa.** `vocabulario.html` (Tarjetas) lee `?data=words-NN.json`:
  - Fuera el donut, Chart.js, el texto de adulto, el pie y los comentarios de
    plantilla. Queda: título, una línea de instrucciones, filtros por tema
    (sacados de `cat`; en el móvil una fila deslizable, porque 18 temas en varias
    filas tapaban las tarjetas) y las tarjetas que se voltean.
  - Cada tarjeta lleva 🔊 para oír la palabra sin voltearla. Las palabras largas
    usan letra algo menor para no salirse.
  - Las 36 palabras escritas a mano de la Unidad 5 se sustituyen por
    `words-05.json`: 31 ya estaban ahí; las 5 que faltan son genéricas ("sit",
    "sleep", "colors", "make noise", "play / sing").
  - `vocabulario.html` sin `?data=` redirige a `?data=words-05.json`.
  - El menú pone las Tarjetas delante de cada trivia (y en el examen) igual que
    Unir, y se quitó la entrada `vocabulario.html` de `units.json`.
  - **Verificado en Chromium**: las 11 unidades sin ninguna cara desbordada,
    filtros, volteo, 🔊, redirección, orden del menú; más el verificador.
- **Fase 5 completa.** Pasada de `improve-animations` (detalle en `plans/README.md`):
  - Ventana de resultado: 240 ms desde 96 % sin rebote (antes 500 ms desde 50 %
    con rebote; ahora sale tras cada ronda).
  - Giro de Tarjetas 600 → 300 ms; acierto 500 → 200 ms y más contenido; sacudida
    400 → 300 ms en todas las páginas; barra de progreso con `scaleX` en vez de
    `width`.
  - Nuevo: las fichas de Unir entran fila a fila (40 ms) al empezar cada ronda.
  - Lo que ya estaba bien y no se tocó: el hundido de los botones del menú, el
    toque de las fichas y el confeti.
  - Verificador ampliado con 005–008: enlace al menú, sin `generativelanguage`,
    confeti que cae y se limpia (estrellas quietas con movimiento reducido) y
    Unir sin scroll en 390 px con las 6 parejas más largas.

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
| M1 | ~~Degradado morado-azul de plantilla y estrellas flotando como relleno~~ **Resuelto** en la fase 2 (§0). | — | Hecho |
| M2 | ~~Rejilla de 3 columnas iguales con tarjetas indistinguibles; 7 de 13 usan 🎯~~ **Resuelto** en la fase 2 (§0). | — | Hecho |
| M3 | ~~Orden arbitrario y sin agrupar por unidad; el examen próximo no se distingue del resto~~ **Resuelto** en la fase 2 (§0). | — | Hecho |
| M4 | ~~"Escucha → Aprende → Juega" parecen botones pero son `<div>` sin acción. Ocupan el primer pantallazo para nada.~~ **Resuelto** en la fase 2 (§0). | — | Hecho |
| M5 | ~~Los filtros mezclan **tipo** de juego (Trivia, Juego, Vocabulario) con **materia** (Ciencia). "Juego" no dice nada: todo es un juego.~~ **Resuelto** en la fase 2 (§0). | — | Hecho |
| M6 | ~~En el móvil: 13 tarjetas apiladas = **4.371 px de scroll** para encontrar una~~ **Resuelto** en la fase 2 (§0). | — | Hecho |
| M7 | ~~Textos que mezclan idiomas y descripciones en minúscula.~~ **Resuelto en el menú**: titula por unidad y capitaliza. El bot sigue escribiéndolos igual (fase 2.7). | — | Hecho (menú) |
| M8 | ~~Pastilla de categoría y contador de palabras redundantes.~~ **Resuelto**: el menú nuevo no los muestra. | — | Hecho |
| M9 | ~~El pie de página habla al desarrollador: "Abre cualquier juego… directamente desde los archivos"~~ **Resuelto** en la fase 2 (§0). | — | Hecho |
| M10 | ~~Los emoji dependen del sistema: 🃏 sale como un contorno negro en Linux/Windows y la marca cambia según el dispositivo~~ **Resuelto** en la fase 2 (§0). | — | Hecho |
| M11 | ~~No hay progreso visible: ni estrellas, ni "jugado", ni "sigue aquí"~~ **Resuelto** en la fase 2 (§0). | — | Hecho |
| M12 | ~~No hay favicon~~ **Resuelto** en la fase 2 (§0). | — | Hecho |

## 3. Hallazgos de los juegos

### Trivia (`vocabulario-unidad.html`, y sus copias `triviaScience.html` y `vocabulario-science.html`)

| # | Problema | Evidencia | Gravedad |
|---|---|---|---|
| J1 | ~~No hay forma de volver al menú.~~ **Resuelto** en la fase 1 (§0). | — | Hecho |
| J2 | ~~La puntuación no mide nada.~~ **Resuelto:** solo cuenta el primer intento, y hay resumen y repaso (§0). | — | Hecho |
| J3 | ~~**El premio final está roto.**~~ **Resuelto:** se quitó el cuento de IA y ahora cae confeti (§0). | — | Hecho |
| J4 | ~~Sesiones de 52 a 89 preguntas seguidas.~~ **Resuelto:** rondas de 10 con pausa y sesión guardada (§0). | — | Hecho |
| J5 | ~~Solo hay una dirección y solo se reconoce.~~ **Resuelto:** modos Recordar y Escribir (§0). | — | Hecho |
| J6 | ~~Las opciones bloqueadas se ven grises.~~ **Resuelto:** opciones tapadas con 🔒 y botón 🔊 grande (§0). | — | Hecho |
| J7 | ~~Distractores aleatorios de toda la lista.~~ **Resuelto:** salen de la misma categoría (§0). | — | Hecho |
| J8 | ~~No se muestra la respuesta correcta.~~ **Resuelto:** se revela en verde al segundo fallo (§0). | — | Hecho |
| J9 | ~~El audio depende de un endpoint no oficial.~~ **Resuelto:** `speechSynthesis` primero, Translate de reserva (§0). | — | Hecho |
| J10 | ~~En escritorio la tarjeta flota en una pantalla vacía.~~ **Resuelto** (§0). | — | Hecho |
| J11 | ~~Tres copias del motor de trivia.~~ **Resuelto:** Science va por JSON y las dos páginas redirigen (§0). | — | Hecho |

### Parejas — eliminado

Se borró (§0). Lo que fallaba sirve de requisito para el sustituto (fase 3.6):

- Ponía **72 cartas boca arriba a la vez**. En el móvil eran 24 filas y había que
  buscar la pareja haciendo scroll, recordando lo que ya había salido de pantalla.
- El texto era de 12–13 px y las traducciones se cortaban ("verde, negro, rojo…").
- Solo traía la Unidad 5, con los datos dentro del HTML.

### Flashcards (`vocabulario.html`)

| # | Problema | Gravedad |
|---|---|---|
| F1 | ~~Empieza con un donut y un texto de adulto.~~ **Resuelto** en la fase 4: fuera el donut, Chart.js y el texto (§0). | Hecho |
| F2 | ~~Solo trae la Unidad 5, con datos dentro del HTML.~~ **Resuelto:** lee `?data=words-NN.json` y el menú la pone en cada unidad (§0). | Hecho |

---

## 4. Dirección visual propuesta: "cuaderno de explorador"

Que siga siendo para niños, pero con personalidad propia y sin pinta de plantilla.

- **Fondo.** Fuera el degradado #667eea→#764ba2. En su lugar, un papel cálido
  (`#FFF8EC`) con una trama de puntos muy suave, como una libreta, y un solo color
  de marca intenso: **azul tinta** (decidido). Punto de partida: `#1E3A8A` como
  color principal, `#14275E` para la sombra dura y `#DBE4FF` como tinte claro; se
  ajustan a ojo en la fase 2 contra el papel `#FFF8EC`. Los colores
  por tipo de juego (amber, sky, green) se quedan como acentos **con significado**:
  un color = un tipo de juego, siempre.
- **Tarjetas "pegatina".** Fondo de color plano, borde de 2–3 px oscuro y una
  **sombra dura desplazada** (`box-shadow: 0 6px 0 <tono oscuro del mismo color>`),
  que al pulsar se hunde. Se nota "botón de juego" sin brillo genérico. Las sombras
  van teñidas del color de cada tarjeta, nunca negras.
- **Tipografía.** Nunito se queda para el texto. Para los títulos se añade una display
  redonda con más carácter, cargada también por `<link>`: **Baloo 2** (decidido). Se usa la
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

### Fase 2 — Menú nuevo ✅ hecha salvo el punto 7 (ver §0)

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

### Fase 3 — Juegos que enseñan ✅ hecha (ver §0)

1. **Rondas de 10 palabras** con barra de progreso por ronda y pausa entre rondas.
   El avance se guarda: se puede salir y volver. (J4)
2. **Distractores de la misma categoría** cuando haya 3 o más palabras en ella. (J7)
3. **Tres modos** por unidad, desde el mismo `words-NN.json`:
   - *Reconocer*: inglés → español. Es el modo actual.
   - *Recordar*: español → inglés, con opciones en inglés.
   - *Escribir*: se ve el emoji y el español, y se teclea la palabra inglesa. Acepta
     mayúsculas y espacios, y da pistas letra a letra. Es el más cercano al examen. (J5)
4. **Audio. Se mantiene "escucha primero"** (decidido): oír la palabra es parte del
   objetivo, así que hay que tocar para escucharla antes de poder responder, y no
   hay reproducción automática. Lo que cambia es cómo se ve: un botón 🔊 grande y
   explícito, y las opciones visibles pero "tapadas" (con un candado o una cortina
   del color de marca), no grises como si estuvieran rotas. Usar `speechSynthesis`
   con voz `en-US` como primera opción y dejar el endpoint de Translate solo como
   reserva. (J6, J9)
5. En escritorio, la tarjeta y las opciones ocupan la altura útil, con la cabecera
   compacta en una sola línea. (J10)
6. ✅ **Nuevo juego de emparejar, pensado para el móvil** (sustituye a Parejas):
   `emparejar.html`, dos columnas. La forma se decidió así; estos son los requisitos que dejó el anterior:
   - Que quepa en una pantalla de 390 px **sin scroll**: como máximo 5–6 parejas
     por ronda.
   - Que lea `?data=words-NN.json`, para que sirva para cualquier unidad publicada
     por el bot.
   - Que el texto sea de 16 px o más y que las traducciones no se corten.
   - Por ejemplo: dos columnas (inglés | español) en las que se toca una palabra de
     cada lado y se unen. Es más directo con el dedo que voltear cartas.

### Fase 4 — Consolidar (menos copias, menos deuda) ✅ hecha (ver §0)

1. ✅ **Hecho en la fase 3.** Science pasó a `words-science-cuerpo.json` y
   `words-science-comida.json`; las dos páginas viejas quedan como redirecciones.
   Una sola copia del motor de trivia. (J11)
2. ✅ **Hecho** (ver §0). Hacer `vocabulario.html` (flashcards) reutilizable con `?data=words-NN.json`,
   igual que la trivia. Así cada unidad publicada por el bot tiene sus tarjetas sin
   tocar HTML. Hay que quitar el donut y el texto de adulto. (F1, F2)
   - Ojo: esto añade una "página reutilizable" más, y el emparejar de la fase 3.6
     sería otra. CLAUDE.md dice que las dos actuales no se fusionan; estas tampoco,
     porque cada una ejercita algo distinto.

### Fase 5 — Movimiento y verificación ✅ hecha (ver §0)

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

## 7. Decisiones tomadas (antes de la fase 2)

1. **Color de marca: azul tinta.** Detalle de tonos en §4.
2. **Fuente de títulos: Baloo 2.** Se carga por `<link>` de Google Fonts junto a
   Nunito, que sigue para el texto.
3. **"Escucha primero": se mantiene.** Hay que oír la palabra antes de responder,
   porque el objetivo incluye la pronunciación. La fase 3.4 solo cambia cómo se
   ve el bloqueo, no la regla.
