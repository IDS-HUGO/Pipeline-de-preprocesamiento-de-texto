
# AI_USAGE.md — Declaración de uso de Inteligencia Artificial

**Laboratorio:** Lab 1 — Pipeline de preprocesamiento de texto

**Curso:** Minería de Datos · Unidad 2 · UPCh 2026A

**Herramienta utilizada:** Claude (Anthropic) — [claude.ai](https://claude.ai)

**Modelo:** Claude Haiku 4.5

---

## ¿Para qué se usó la IA?

Se utilizó Claude como apoyo puntual para resolver dudas de sintaxis y revisar lógica en celdas específicas. Las decisiones de diseño del pipeline (acentos, stopwords, stemming/lemma) fueron tomadas por el equipo con base en el razonamiento discutido en clase y verificado experimentalmente.

---

## Detalle por celda

### Celda 1.a — Estadísticas de longitud

**Consulta realizada:** Se preguntó la diferencia entre `str.split()` y `str.split(' ')` para entender si el conteo de palabras era correcto con espacios múltiples.

**Lo que aportó la IA:** Explicó que `str.split()` sin argumentos colapsa cualquier secuencia de espacios en blanco, por lo que es más robusto para texto con ruido que `str.split(' ')`.

**Código final escrito por el equipo:**

```python
n_docs = len(df)
media_chars = df['n_chars'].mean()
df['n_palabras'] = df['texto'].str.split().str.len()
media_palabras = df['n_palabras'].mean()
```

**Qué se cambió:** Nada del código. Se comprendió el razonamiento antes de escribirlo.

---

### Celda 1.b — Detección de ruido (RE_HTML y RE_EMOJI)

**Consulta realizada:** Se preguntó qué rangos Unicode cubren los emojis del corpus y cómo se estructura una regex para capturar etiquetas HTML genéricas.

**Lo que aportó la IA:** Indicó que `<[^>]+>` captura cualquier etiqueta HTML y proporcionó los rangos Unicode para emojis comunes.

**Código final escrito por el equipo:**

```python
RE_HTML  = re.compile(r'<[^>]+>')
RE_EMOJI = re.compile(
    "[" + "\U0001F600-\U0001F64F" + "\U0001F300-\U0001F5FF"
        + "\U0001F680-\U0001F6FF" + "\U0001F1E0-\U0001F1FF"
        + "\U00002700-\U000027BF" + "\U0001FA00-\U0001FA6F"
        + "\U0001FA70-\U0001FAFF" + "]+", flags=re.UNICODE
)
```

**Qué se cambió:** Se verificaron manualmente los tres emojis del corpus (😟 U+1F61F, 🦟 U+1F99F, 🤖 U+1F916) contra los rangos para confirmar cobertura real antes de dejarlo.

---

### Celda 2.b — Función `normalizar()`

**Consulta realizada:** Se preguntó cómo eliminar diacríticos en Python usando `unicodedata`.

**Lo que aportó la IA:** Explicó el truco NFD → filtrar categoría `Mn` → NFC y por qué funciona.

**Código final escrito por el equipo:** La función completa. El orden de los pasos (NFC → minúsculas → limpiar ruido → NFD si aplica → NFC → colapsar espacios) fue decidido por el equipo.

**Qué se cambió:** Se probó con "sequía" → "sequia" y con "más" → "mas" para confirmar el comportamiento antes de fijar `quitar_acentos=True` como default.

---

### Celda 4 — Tabla de comparación stemming vs. lemma

**Consulta realizada:** Se preguntó cómo extraer el lema de una sola palabra con spaCy (sin procesar texto completo).

**Lo que aportó la IA:** Mostró que `nlp("palabra")[0].lemma_` devuelve el lema del primer token.

**Código final escrito por el equipo:** El bucle de comparación y la selección de las 10 palabras de muestra representativas del corpus.

**Qué se cambió:** Se eligieron palabras del corpus real (no ejemplos genéricos) para que la tabla refleje el impacto en los documentos que se van a indexar.

---

## Lo que NO fue asistido por IA

* La decisión de conservar `'no'` y `'sin'` como negadores semánticos fue tomada directamente al revisar el corpus y el documento d06 ("No se reportaron daños").
* La decisión de usar lemmatización sobre stemming se basó en los números obtenidos al correr la celda 4.a, no en una recomendación de la IA.
* El orden del pipeline en `preprocesar()` fue establecido por el equipo para garantizar que corpus y consultas pasen por exactamente los mismos pasos en el Lab 2.

---

## Resumen

| Componente                               | Generado por IA              | Escrito por el equipo             | Revisado y comprendido |
| ---------------------------------------- | ---------------------------- | --------------------------------- | ---------------------- |
| RE_HTML, RE_EMOJI (rangos)               | consulta puntual             | equipo escribió el código final | ESTO SI                |
| `normalizar()`                         | consulta puntual (truco NFD) | equipo escribió la función      | ESTO SI                |
| `tokens_stemming()`/`tokens_lemma()` | no                           | equipo                            | ESTO SI                |
| `preprocesar()`                        | no                           | equipo                            | ESTO SI                |
| Estadísticas 1.a                        | consulta puntual             | equipo escribió el código       | ESTO SI                |
| Decisiones justificadas                  | no                           | equipo                            | ESTO SI                |

---

## Declaración de responsabilidad

El uso de IA se limitó a consultas puntuales de sintaxis y dudas conceptuales, equivalentes a consultar documentación oficial. Todo el código fue escrito, ejecutado y comprendido por el equipo. Las decisiones de diseño fueron tomadas por el equipo y pueden ser defendidas oralmente sin apoyo externo.
