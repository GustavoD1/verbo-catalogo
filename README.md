# Catálogo de Verbo

`catalogo.json` es lo único que la app descarga (cuando hay conexión) para mostrar recomendaciones y libros gratuitos.
Se publica como página estática gratuita (GitHub Pages) y se edita a mano: cada cambio en el JSON llega a todos los usuarios al abrir la app.

## Formato (`version: 1`)

```json
{ "version": 1,
  "secciones": [
    { "titulo": "Más clásicos gratis",
      "libros": [ { "id": "niebla", "titulo": "…", "autor": "…", "resumen": "…",
                    "epub": "https://…/libro.epub" } ] },
    { "titulo": "Para ti",
      "libros": [ { "id": "sapiens", "titulo": "…", "autor": "…", "resumen": "…" } ] } ] }
```

- `epub` presente → libro **gratuito**: la app ofrece «Descargar y añadir».
- Sin `epub` → **recomendación**: la app ofrece «Buscar en librerías» (usa `enlace` si lo hay; si no, una búsqueda en todostuslibros.com). La app no vende nada.
- `portada` (opcional): URL https de una carátula. Sin ella, la app dibuja una tipográfica.
- Solo se aceptan URLs `https`. Límites: 20 secciones, 100 libros por sección, JSON < 2 MB.

## Reglas para incluir libros gratuitos

Solo obras de dominio público **en España**: autor fallecido hace más de 80 años (hasta 1945 a fecha de hoy) o más de 70 si murió desde 1987. Fuente: Project Gutenberg u otra con licencia explícita. Las sinopsis de recomendaciones se escriben a mano o salen de fuentes abiertas (Open Library); no se copian de editoriales.
