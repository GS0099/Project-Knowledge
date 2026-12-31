# Guía base de trabajo con Claude: TFM de rigging y animación

Actualizada: 2026-12-31. Origen: repositorio `Project-Knowledge`.

**Ámbito [Confirmado]:** sobre todo proyectos de TFM de rigging y animación, en Autodesk Maya (versión por concretar).

**Cómo leerla.** Cada punto lleva una marca según su respaldo:

- **[Confirmado]**: consta en los archivos, el historial de Git o los chats revisados.
- **[Skill]**: lo exige la skill `llm-council`. Es de su autor y solo aplica al usarla.
- **[Propuesta]**: sugerencia de Claude, aún sin aprobar. Acéptala, cámbiala o bórrala.

**Fuentes:** el único archivo del repositorio (`.claude/skills/llm-council/SKILL.md`), su único commit y las dos sesiones anteriores de Claude Code. No había `CLAUDE.md`, instrucciones de proyecto ni memorias guardadas. Los chats y proyectos de claude.ai no se pudieron consultar. En lo revisado no había material de rigging, animación ni TFM: todo lo específico de ese ámbito es [Propuesta]. **La normativa de la universidad y las indicaciones del tutor mandan siempre sobre esta guía.**

---

## 1. Flujo de trabajo

### 1.1 Incorporar una skill externa [Confirmado]

Es el único flujo completo que hemos ejecutado (2026-09-09):

1. Se pide la instalación con el enlace al repositorio de origen.
2. Claude clona el origen fuera del proyecto y lee `SKILL.md` y `README.md`.
3. Comprueba el estado del repositorio de destino: rama, commits y skills existentes.
4. Copia el archivo a `.claude/skills/<nombre>/SKILL.md`.
5. Hace commit en una rama de trabajo, con un mensaje que dice qué se añade y de dónde viene.
6. Sube la rama y verifica que el commit está en el remoto.
7. Informa de qué hizo, cómo se usa y si falta algo por parte del usuario.

### 1.2 Tomar una decisión con el consejo [Skill]

Instalado, pero sin ningún uso en las sesiones revisadas.

1. **Activar:** «council this», «pressure-test this», «war room this»…
2. **Encuadrar:** Claude busca contexto en el proyecto y formula la pregunta de forma neutral. Si es demasiado vaga, hace una sola pregunta.
3. **Consultar:** cinco asesores responden en paralelo, con 150-300 palabras cada uno: Contrarian, First Principles, Expansionist, Outsider y Executor.
4. **Revisar:** cinco revisores evalúan las respuestas anonimizadas, con menos de 200 palabras cada uno.
5. **Sintetizar:** el presidente expone acuerdos, choques, puntos ciegos, una recomendación y un único primer paso.
6. **Entregar:** en el chat, en Markdown. La transcripción se guarda solo si se pide o si la decisión es importante.

Sirve cuando equivocarse sale caro. No sirve para datos con una sola respuesta, resúmenes ni encargos de redacción.

### 1.3 Flujo de un TFM de rigging y animación [Propuesta]

Cada fase se cierra con su comprobación antes de pasar a la siguiente.

| Fase | Trabajo | Se cierra cuando |
|---|---|---|
| 1. Marco | Normativa, rúbrica, fechas, software y versión | La ficha (sección 4) está completa |
| 2. Propuesta | Problema, pregunta u objetivo, alcance y aportación | El tutor la valida |
| 3. Estado del arte | Técnicas, herramientas y producciones comparables | Cada fuente está leída y registrada, y justifica el enfoque |
| 4. Diseño | Requisitos de movimiento, referencias y criterios de evaluación | Se sabe qué debe hacer el rig y cómo se medirá |
| 5. Prototipo | Rig mínimo de la zona de mayor riesgo | La solución técnica funciona en pequeño |
| 6. Rig | Esqueleto, controles, skinning, correctivos y facial si procede | Supera las pruebas de la sección 2 |
| 7. Animación | Bloqueo, spline, pulido y revisión | Los planos demuestran lo que el TFM afirma |
| 8. Evaluación | Pruebas con los criterios de la fase 4 | Hay resultados, incluidos los desfavorables |
| 9. Memoria y defensa | Redacción final, figuras, vídeo y presentación | Cumple normativa y rúbrica |

La memoria se escribe durante todo el proceso: al cerrar cada fase se guardan capturas, decisiones, problemas y versiones del archivo.

**Reparto del trabajo**

- **Claude:** estructura, revisión de textos, scripts, planes de prueba, comparación de alternativas y preguntas de tribunal.
- **Autor del TFM:** decisiones, trabajo en el software 3D, juicio artístico, verificación de fuentes y texto final.
- Claude no da por bueno un rig o una animación que no ha visto: necesita capturas, vídeo, datos o el código.

### 1.4 Decidir qué hacer y cómo hacerlo

**[Confirmado]** El usuario quiere que estas decisiones se tomen en conjunto y que los proyectos anteriores sirvan de ejemplo.

**[Propuesta]** Se decide en este orden, porque cada respuesta limita la siguiente:

1. **Qué proyecto:** tema, personaje y pregunta que resuelve.
2. **Qué alcance:** qué entra, qué queda fuera y cuánto tiempo hay.
3. **Qué técnica en Maya:** rig propio o autorig, tipo de facial, correctivos, scripts.
4. **Cómo se demuestra:** pruebas, planos de animación y criterios.

Para cada decisión:

1. Claude mira cómo se resolvió en los proyectos de ejemplo.
2. Presenta dos o tres opciones con ventajas, coste y riesgo, y recomienda una.
3. Si equivocarse sale caro, se usa el consejo (1.2).
4. **El usuario decide.** Claude no avanza a la siguiente fase sin esa decisión.
5. Se anota en el registro (sección 4) con su motivo.

Del ejemplo se reutiliza el método: pasos, estructura, nivel de detalle y tono. El tema, los textos y los resultados son propios de cada proyecto.

---

## 2. Reglas, tono y estándares de calidad

**No consta ninguna regla de tono, estilo o calidad definida por el usuario.** Lo siguiente es un punto de partida.

### Tono e idioma

- [Confirmado] El usuario ha escrito en español y en inglés; las dos últimas conversaciones son en español.
- [Propuesta] Responder en el idioma del mensaje.
- [Propuesta] Ser directo y claro, empezar por el resultado y explicar los tecnicismos necesarios.

### Memoria académica [Propuesta]

- Registro formal, claro y consistente, con la norma de citación que exija la universidad.
- Ninguna referencia inventada. Toda cita se comprueba en la fuente original; si no se puede, se marca «pendiente de verificar».
- Cada afirmación se apoya en una fuente, una prueba propia o se presenta como opinión.
- Objetivos, metodología, resultados y conclusiones se corresponden uno a uno.
- Las decisiones técnicas se justifican frente a una alternativa: «se eligió X en lugar de Y porque…».
- Terminología única: cada término en inglés (skinning, IK/FK, blendshape) se define una vez y se usa siempre igual.
- El uso de IA se declara según la normativa del centro.

### Rig [Propuesta]

- Nomenclatura y jerarquía coherentes, con lado y función en el nombre.
- Controles con transformaciones a cero en la pose inicial y canales no usados bloqueados.
- Deformación probada en poses extremas: hombros, codos, muñecas, cadera, rodillas y cuello.
- Cambio IK/FK sin saltos, si el rig lo incluye.
- Escala global sin roturas ni dobles transformaciones.
- Rendimiento medido en fps, indicando equipo y escena.
- Si se exporta a un motor, prueba de ida completa: escala, ejes, huesos y animación.
- Prueba de uso por otra persona que no haya construido el rig.

### Animación [Propuesta]

- Referencia identificada para cada acción.
- Poses, silueta, peso, arcos y ritmo revisados antes de pulir curvas.
- Sin deslizamiento de pies, penetraciones ni saltos no intencionados.
- Cada plano tiene una función en el TFM: demostrar una capacidad del rig o responder a un objetivo.

### Trabajo con Claude [Propuesta]

- Distinguir hechos, inferencias y propuestas, y decir qué no se pudo comprobar.
- Indicar siempre la versión de Maya y los plugins al pedir scripts o pasos.
- Probar los scripts en una copia de la escena.

### Dentro del consejo [Skill]

- Los asesores defienden su ángulo sin matizar; el equilibrio llega en la síntesis.
- Los desacuerdos se muestran, no se suavizan.
- La recomendación es concreta: nunca «depende».
- El presidente puede contradecir a la mayoría si el razonamiento lo justifica.

---

## 3. Decisiones clave y errores a evitar

### Decisiones tomadas [Confirmado]

| Decisión | Consecuencia |
|---|---|
| Instalar `llm-council` desde [aiwithremy/claude-skills-llm-council](https://github.com/aiwithremy/claude-skills-llm-council) | Disponible para decisiones importantes |
| Instalarla en el proyecto, no a nivel personal (lo eligió Claude) | Viaja con el repositorio; en un proyecto nuevo hay que copiarla |
| Copiar solo `SKILL.md`, sin el `README.md` | La autoría consta en el commit, no en un archivo |

### Problemas detectados [Confirmado]

- **La skill se contradice.** El paso 5 prohíbe generar HTML, pero la última nota pide cuidar «the HTML output». Conviene borrar esa nota y mantener la entrega en el chat.
- **La skill guarda en una carpeta que no existe.** Las transcripciones van a `active/`. Hay que crearla o cambiar la ruta.
- **Las frases de activación están solo en inglés.** Si se trabaja en español, conviene añadir equivalentes como «consulta al consejo».
- **Las reglas no están escritas.** Sin `CLAUDE.md`, cada sesión empieza sin saber cómo queremos trabajar.

### Errores a evitar

- [Skill] Consultar a los asesores uno tras otro: las primeras respuestas contaminan las siguientes.
- [Skill] Revisar sin anonimizar: se juzga al autor y no el argumento.
- [Skill] Usar el consejo para preguntas triviales.
- [Propuesta] Instalar material externo sin leerlo entero antes.
- [Propuesta] Abarcar demasiado: un rig acotado y evaluado vale más que uno completo sin validar.
- [Propuesta] Empezar el rig sin saber qué movimientos debe permitir.
- [Propuesta] Cambiar topología o proporciones con el skinning avanzado.
- [Propuesta] Dejar la memoria para el final y perder las evidencias del proceso.
- [Propuesta] Escribir un manual del software en vez de explicar decisiones y resultados.
- [Propuesta] Concluir que el rig es «eficiente» o «intuitivo» sin haberlo medido.
- [Propuesta] Usar modelos, rigs o captura de movimiento sin revisar licencia ni acreditar autoría.
- [Propuesta] Sobrescribir el único archivo de escena en vez de guardar versiones.
- [Propuesta] Subir a un repositorio público material inédito o de terceros.
- [Propuesta] Dejar decisiones solo en el chat.

---

## 4. Arranque de un proyecto nuevo

1. [ ] Copiar esta guía al proyecto nuevo.
2. [ ] Copiar `.claude/skills/llm-council/`, corrigiendo antes los problemas de la sección 3.
3. [ ] Añadir uno o dos proyectos anteriores como ejemplo, indicando qué gustó y qué no se repetiría.
4. [ ] Completar la ficha con las decisiones de 1.4.
5. [ ] Aprobar, cambiar o borrar cada [Propuesta].
6. [ ] Pasar las reglas aprobadas a `CLAUDE.md` (Claude Code) o a las instrucciones del proyecto (claude.ai).

### Ficha del proyecto

```markdown
**Académico**
- Título provisional:
- Universidad, máster y tutor:
- Normativa y rúbrica (adjuntar):
- Extensión, idioma y norma de citación:
- Política sobre uso de IA:
- Fechas: propuesta / borrador / depósito / defensa:

**Investigación**
- Problema:
- Pregunta u objetivo general:
- Objetivos específicos:
- Aportación propia:
- Fuera de alcance:

**Producción**
- Personaje o criatura (tipo, estilo, origen del modelo y licencia):
- Versión de Maya, plugins y renderizador o motor:
- Movimientos que el rig debe permitir:
- Facial, ropa, pelo o simulación (sí/no):
- Planos de animación y duración:

**Evaluación y entrega**
- Criterios y método de prueba:
- Personas que probarán el rig:
- Entregables (memoria, rig, vídeo, scripts):

**Trabajo con Claude**
- Qué puede hacer sin preguntar:
- Qué requiere aprobación:
```

### Encargos listos para usar [Propuesta]

- «Con esta ficha y esta rúbrica, dime qué falta o qué es demasiado amplio en mi propuesta.»
- «Comprueba que cada objetivo tiene metodología, resultado y conclusión. Haz una tabla con los huecos.»
- «Crea un plan de pruebas para este rig a partir de los movimientos requeridos.»
- «Consulta al consejo (`llm-council`): ¿rig propio desde cero o autorig modificado para este TFM?»
- «Actúa como tribunal: hazme diez preguntas difíciles sobre esta memoria, de una en una.»

### Registro de decisiones

| Fecha | Decisión | Motivo | Alternativa descartada |
|---|---|---|---|
| | | | |
