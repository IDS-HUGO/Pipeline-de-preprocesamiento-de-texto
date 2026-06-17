
# Lab 1 — Pipeline de Preprocesamiento de Texto

**Minería de Datos · Unidad 2 — Del texto al significado · UPCh 2026A**

---

## Descripción del proyecto

Este laboratorio construye un **pipeline completo de preprocesamiento de texto en español** que convierte noticias crudas (con ruido real: URLs, emojis, HTML, acentos faltantes, dobles espacios) en listas de términos limpios listos para indexar.

El corpus consiste en  **14 noticias sintéticas de Chiapas** . El pipeline procesado (`corpus_procesado.json`) es el insumo directo del Lab 2 para construir un motor de búsqueda con índice invertido.

---

## Estructura del repositorio

```
lab1_entrega/
├── lab1_preprocesamiento.ipynb   # Notebook principal (ejecutado con salidas)
├── corpus_crudo.json             # Corpus original (generado al correr el notebook)
├── corpus_procesado.json         # Corpus tokenizado/lematizado (generado al correr el notebook)
├── requirements.txt              # Dependencias del proyecto
├── README.md                     # Este archivo
└── AI_USAGE.md                   # Declaración de uso de IA
```

---

## Cómo ejecutar

### 1. Crear y activar el entorno virtual

```bash
python -m venv .venv

# Linux / Mac
source .venv/bin/activate

# Windows
.venv\Scripts\activate
```

### 2. Instalar dependencias

```bash
pip install -r requirements.txt
```

### 3. Descargar el modelo de español de spaCy

```bash
python -m spacy download es_core_news_sm
```

### 4. Abrir y ejecutar el notebook

```bash
jupyter notebook lab1_preprocesamiento.ipynb
# o en VS Code:
code lab1_preprocesamiento.ipynb
```

Ejecutar todas las celdas en orden ( **Run All** ). Esto genera `corpus_crudo.json` y `corpus_procesado.json` automáticamente.

**Requisitos:** Python 3.8+

---

## Decisiones de diseño del pipeline

### 1. Acentos — `quitar_acentos=True`

**A favor de quitar:** El corpus tiene ruido real (palabras sin tilde: "sequia", "hidrica", "cafe"). Si conservamos acentos, "sequía" y "sequia" serían términos distintos en el índice, partiendo en dos la frecuencia del mismo concepto.

**En contra de quitar:** En español los acentos son semánticamente distintivos: "mas" ≠ "más", "el" ≠ "él", "si" ≠ "sí".

**Decisión final: quitar acentos.** El argumento que pesa más es el **recall** del buscador. Los usuarios reales en móvil raramente escriben acentos; si el índice los conserva y la consulta no los trae, no habrá match. La pérdida semántica del colapso "mas/más" es menor que perder documentos relevantes por falta de tilde.

---

### 2. Stopwords — conservar `'no'` y `'sin'`

La lista por defecto de spaCy (español) incluye `'no'` y `'sin'` como stopwords, pero en el dominio de noticias son  **operadores de negación semánticamente críticos** :

* `'no'`: "**No** se reportaron víctimas" (d06) versus "se reportaron víctimas" son oraciones con significado opuesto. Eliminar `'no'` colapsa ambas en los mismos tokens.
* `'sin'`: "**sin** mantenimiento", "**sin** víctimas" — el negador modifica sustantivos que sí son keywords del dominio.

En un motor de búsqueda booleano (Lab 2), un usuario que busque `"no víctimas"` espera recuperar notas tranquilizadoras, no notas de desastre.

---

### 3. Stemming vs. Lemmatización — **lemmatización**

| Método                | |V| (vocabulario único) |
| ------------------------ | -------------------------- |
| Stemming (Snowball)    | menor                    |
| Lemmatización (spaCy) | mayor                    |

Aunque el stemming produce un vocabulario más compacto, lo hace con raíces ilegibles (e.g., "inundaciones" → "inund", "exportacion" → "export"). La **lemmatización** produce formas base reales del español ("inundar", "exportar"), lo que:

1. **Mantiene el índice legible** y depurable para el Lab 2.
2. **Evita colapsos incorrectos** que el stemmer puede generar por truncación ciega.
3. **Aprovecha el modelo morfológico** de `es_core_news_sm`, entrenado específicamente en español.

La pérdida de compresión adicional de vocabulario es aceptable para un corpus de 14 documentos.

---

## Resultados esperados

Al ejecutar el notebook completo se obtiene:

* Estadísticas del corpus (14 docs, longitud media en chars y palabras)
* Detección de ruido por documento (URLs en d01, d07; emojis en d01, d11, d14)
* Comparación tokenización ingenua vs. spaCy
* Vocabulario stemming vs. lemmatización con tabla de diferencias
* `corpus_procesado.json` con los 14 documentos lematizados listos para Lab 2

---

## Autores

Estudiantes de Minería de Datos — UPCh 2026A
