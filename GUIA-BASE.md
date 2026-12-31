# Guía base de trabajo con Claude

Actualizada: 2026-12-31. Origen: repositorio `Project-Knowledge`.

**Cómo leerla.** Cada punto lleva una marca según su respaldo:

- **[Confirmado]**: consta en los archivos, el historial de Git o los chats revisados.
- **[Skill]**: lo exige la skill `llm-council`. Es de su autor y solo aplica al usarla.
- **[Propuesta]**: sugerencia de Claude, aún sin aprobar. Acéptala, cámbiala o bórrala.

**Fuentes:** el único archivo del repositorio (`.claude/skills/llm-council/SKILL.md`), su único commit y las dos sesiones anteriores de Claude Code. No había `CLAUDE.md`, instrucciones de proyecto ni memorias guardadas. Los chats y proyectos de claude.ai no se pudieron consultar.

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

### 1.3 Ciclo general para cualquier tarea [Propuesta]

1. **Encargo:** objetivo, destinatario, formato y criterio de «terminado».
2. **Contexto:** Claude revisa los archivos antes de preguntar.
3. **Decisión:** si hay alternativas con consecuencias, se usa el consejo.
4. **Ejecución:** en una rama de trabajo.
5. **Verificación:** se comprueba el resultado real, no solo que el comando terminó.
6. **Cierre:** qué se hizo, qué falta y qué decisiones nuevas pasan a la sección 3.

---

## 2. Reglas, tono y estándares de calidad

**No consta ninguna regla de tono, estilo o calidad definida por el usuario.** Lo siguiente es un punto de partida.

### Tono e idioma

- [Confirmado] El usuario ha escrito en español y en inglés; las dos últimas conversaciones son en español.
- [Propuesta] Responder en el idioma del mensaje.
- [Propuesta] Ser directo y claro, empezar por el resultado y explicar los tecnicismos necesarios.

### Calidad

- [Propuesta] Distinguir hechos, inferencias y propuestas. No rellenar huecos con suposiciones.
- [Propuesta] Citar la fuente de datos y materiales externos.
- [Propuesta] Decir expresamente qué no se pudo comprobar o completar.
- [Propuesta] Hacer solo lo pedido y ofrecer las ampliaciones aparte.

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
- [Propuesta] Dejar decisiones solo en el chat.

---

## 4. Arranque de un proyecto nuevo

1. [ ] Copiar esta guía al proyecto nuevo.
2. [ ] Copiar `.claude/skills/llm-council/`, corrigiendo antes los problemas de la sección 3.
3. [ ] Completar la ficha.
4. [ ] Aprobar, cambiar o borrar cada [Propuesta].
5. [ ] Pasar las reglas aprobadas a `CLAUDE.md` (Claude Code) o a las instrucciones del proyecto (claude.ai).

### Ficha del proyecto

```markdown
- Proyecto:
- Objetivo:
- Público o destinatario:
- Entregables y formato:
- Idioma y tono:
- Ejemplos de referencia (buenos y malos):
- Criterio de «terminado»:
- Límites (qué no hacer):
- Qué puede hacer Claude sin preguntar:
- Qué requiere aprobación:
```

### Registro de decisiones

| Fecha | Decisión | Motivo | Alternativa descartada |
|---|---|---|---|
| | | | |
