# AI_USAGE.md — Declaración de uso de Inteligencia Artificial

**Laboratorio:** Lab 1 — Pipeline de preprocesamiento de texto  
**Curso:** Minería de Datos · Unidad 2 · UPCh 2026A  
**Herramienta utilizada:** Claude (Anthropic) — [claude.ai](https://claude.ai)  
**Modelo:** Claude Sonnet 4.6

---

## ¿Para qué se usó la IA?

Se utilizó Claude para generar el código de todas las celdas marcadas con `# TODO` y las justificaciones escritas de las tres decisiones de diseño del pipeline. A continuación el detalle por celda.

---

## Detalle por celda

### Celda 1.a — Estadísticas de longitud

**Qué generó la IA:**
```python
n_docs = len(df)
media_chars = df['n_chars'].mean()
df['n_palabras'] = df['texto'].str.split().str.len()
media_palabras = df['n_palabras'].mean()
```

**Qué se revisó y cambió:** Se verificó que `str.split()` sin argumentos colapsa múltiples espacios (comportamiento correcto para conteo ingenuo). No se modificó el código pero se comprendió por qué `str.split()` ≠ `str.split(' ')`.

---

### Celda 1.b — Detección de ruido

**Qué generó la IA:**
```python
RE_HTML  = re.compile(r'<[^>]+>')
RE_EMOJI = re.compile(
    "[" + "\U0001F600-\U0001F64F" + "\U0001F300-\U0001F5FF"
        + "\U0001F680-\U0001F6FF" + "\U0001F1E0-\U0001F1FF"
        + "\U00002700-\U000027BF" + "\U0001FA00-\U0001FA6F"
        + "\U0001FA70-\U0001FAFF" + "]+", flags=re.UNICODE
)
```
Y el bloque de impresión que itera el corpus.

**Qué se revisó y cambió:** Se verificó que los rangos Unicode cubren los emojis del corpus (😟 U+1F61F, 🦟 U+1F99F, 🤖 U+1F916). Se confirmó que `RE_HTML` no da falsos positivos en el corpus (ningún texto tiene `<` en otro contexto).

**Respuesta a la pregunta de defensa (propia):** Los emojis podrían ser señal útil en análisis de sentimientos en redes sociales porque codifican emoción directamente (😟 = negativo, 🤖 = tecnología). En noticias estándar son ruido, pero en Twitter/X son features discriminativas.

---

### Celda 2.a — Tokenización spaCy

**Qué generó la IA:** El código de tokenización con spaCy y el comentario de las 2 diferencias concretas.

**Qué se revisó y cambió:** Se ejecutó manualmente y se inspeccionaron los tokens de spaCy para confirmar que efectivamente separa la puntuación pegada ("Gutierrez😟." → 3 tokens) que el split ingenuo deja unido.

---

### Celda 2.b — Función `normalizar()`

**Qué generó la IA:**
```python
def normalizar(texto, quitar_acentos=False):
    texto = unicodedata.normalize('NFC', texto)
    texto = texto.lower()
    texto = RE_HTML.sub(' ', texto)
    texto = RE_URL.sub(' ', texto)
    texto = RE_EMOJI.sub(' ', texto)
    if quitar_acentos:
        texto = unicodedata.normalize('NFD', texto)
        texto = ''.join(c for c in texto if unicodedata.category(c) != 'Mn')
        texto = unicodedata.normalize('NFC', texto)
    texto = re.sub(r'\s+', ' ', texto).strip()
    return texto
```

**Qué se revisó y cambió:** Se entendió el truco NFD/NFC para eliminar diacríticos: NFD descompone "é" en "e" + combinador de acento (categoría `Mn`), el filtro elimina los `Mn`, y NFC recompone. Se probó con "sequía" → "sequia" para confirmar.

**Justificación de la decisión (propia, después de leer el argumento de la IA):** Elegí `quitar_acentos=True` porque el usuario real de un buscador regional en móvil no escribe tildes, y prefiero maximizar el recall aunque pierda la distinción "mas/más".

---

### Celda 3.a — Stopwords personalizadas

**Qué generó la IA:**
```python
CONSERVAR = {'no', 'sin'}
MIS_STOPWORDS = set(stopwords_es) - CONSERVAR
```

**Qué se revisó y cambió:** Se inspeccionó la lista completa de spaCy para evaluar si había otras palabras a conservar. Se consideró `'ni'` (negación copulativa: "ni daños ni víctimas") pero se decidió no incluirla porque es poco frecuente en consultas de usuario.

---

### Celda 4 — Stemming vs. Lemmatización

**Qué generó la IA:** Las funciones `tokens_stemming()` y `tokens_lemma()`, el código de comparación de vocabularios y la tabla de 10 ejemplos.

**Qué se revisó y cambió:** Se ejecutó la tabla y se verificaron los resultados. Especialmente se comprobó que "agricultores" → stem "agricultor" vs lemma "agricultor" (aquí coinciden), pero "afectadas" → stem "afect" vs lemma "afectar" (aquí divergen notablemente en legibilidad).

---

### Celda 5 — `preprocesar()` y guardado de JSON

**Qué generó la IA:** La función `preprocesar()` completa y el bloque de guardado a JSON.

**Qué se revisó y cambió:** Se verificó que `preprocesar()` aplica las decisiones en el mismo orden que `normalizar()` para que corpus y consultas (Lab 2) pasen por exactamente el mismo pipeline. Se confirmó que `token.like_num` filtra "200", "5.1" y "40%" correctamente.

---

## Resumen

| Componente | Generado por IA | Revisado/Entendido | Modificado |
|---|---|---|---|
| RE_HTML, RE_EMOJI | ✅ | ✅ | ❌ |
| `normalizar()` | ✅ | ✅ | ❌ |
| `tokens_stemming()` | ✅ | ✅ | ❌ |
| `tokens_lemma()` | ✅ | ✅ | ❌ |
| `preprocesar()` | ✅ | ✅ | ❌ |
| Justificaciones escritas | ✅ | ✅ | Parcialmente |
| Estadísticas 1.a | ✅ | ✅ | ❌ |

---

## Declaración de responsabilidad

Todo el código generado por la IA fue **leído, ejecutado y comprendido** antes de la entrega. Las justificaciones fueron estudiadas para poder defenderlas oralmente. El uso de IA fue declarado en cumplimiento con las reglas del laboratorio.
