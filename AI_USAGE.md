# Uso de Inteligencia Artificial

## Herramienta utilizada
- **Claude (Anthropic)** - Asistente de codificacion con capacidades agénticas

## Generado con asistencia de IA

### Pipeline de datos
- Normalizacion L2 por filas para obtener `Mn`, incluyendo manejo de filas con norma cero
- Implementacion de `kmeans`: inicializacion aleatoria multiple (`n_init`), asignacion por distancia euclidiana, actualizacion de centroides y calculo de inercia
- Barrido `k = 2..8` calculando inercia (K-Means propio) y silueta (`silhouette_score` de sklearn), con graficas del metodo del codo y coeficiente de silueta
- Codigo de verificacion de agrupacion para documentos especificos (`d02`, `d04`, `d13`)

### Documentacion
- `AI_USAGE.md` - registro del uso de IA en este laboratorio

---

## Realizado por el estudiante

### Decisiones de diseno
- Implementacion previa de `tf`, `idf`, `tfidf`, `preprocesar` y `coseno` del Lab 2, reutilizadas directamente en este laboratorio
- Definicion de `CONSERVAR = {'no', 'sin'}` como decision de dominio sobre stopwords
- Eleccion final de `K = 5` y asignacion de nombres semanticos a cada cluster con base en los terminos top y documentos miembros 
- Asignacion de nombres a los grupos según sus términos top

### Analisis
- Interpretacion de la curva de inercia lineal: corpus pequeno (14 docs) en alta dimension (~130 terminos) como manifestacion de la maldicion de la dimensionalidad
- Justificacion de `K = 5` sobre `K = 7` aplicando principio de parsimonia ante siluetas similares
- Identificacion de `d13` como documento mal agrupado y conexion con la falla semantica de TF-IDF: `hidrico` ≠ `agua` para un modelo de bolsa de palabras, aunque sean sinonimos en contexto

### Documentacion academica
- Respuestas de defensa: justificacion de normalizacion L2 ligada a la equivalencia entre distancia euclidiana y similitud coseno en la hiperesfera unitaria
- Explicacion de por que el codo es lineal usando el corpus real como evidencia
- Analisis de la falla de agrupacion de `d13` conectado con las limitaciones semanticas de TF-IDF discutidas en la Sesion 2