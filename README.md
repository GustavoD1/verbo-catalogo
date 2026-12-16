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
- `generos` (opcional): ids de género (`ciencia-ficcion`, `fantasia`, `aventura`, `misterio`, `romance`, `historica`, `novela`, `ensayo`, `clasicos`). La app recomienda según ellos; los ids desconocidos se ignoran. Un género con menos de 4 recomendaciones no se muestra. El filtrado se hace en el iPhone: nada de lo que lees sale de él.
- `anio` (opcional): año de la primera edición; la app no recomienda un libro anterior al que ya tienes del mismo autor, y en cada género ordena de más nuevo a más antiguo. Los géneros (salvo `clasicos`) solo enseñan libros sin `epub`: los gratuitos antiguos viven en «Gratis para escuchar».
- `saga` y `orden` (opcionales): nombre de la saga y puesto en ella. Si tienes el libro n de una saga, «Para ti» ofrece el n+1 antes que nada. Hasta 400 libros por sección.
- `portada` (opcional): URL https de una carátula. Sin ella, la app dibuja una tipográfica.
- Solo se aceptan URLs `https`. Límites: 20 secciones, 100 libros por sección, JSON < 2 MB.

## Reglas para incluir libros gratuitos

Solo obras de dominio público **en España**: autor fallecido hace más de 80 años (hasta 1945 a fecha de hoy) o más de 70 si murió desde 1987. Fuente: Project Gutenberg u otra con licencia explícita. Las sinopsis de recomendaciones se escriben a mano o salen de fuentes abiertas (Open Library); no se copian de editoriales.

Comprobación antes de añadir un `epub` (revisada el 2026-12-16 en la ficha RDF de Gutenberg de cada libro):
- Autor, y también editor, traductor, prologuista o ilustrador, fallecidos en 1945 o antes (80 años, contados desde el 1 de enero siguiente). Si la ficha no los nombra o no se pueden comprobar, no se incluye.
- Texto original en castellano: las traducciones de Verne, Dostoievski, Homero, etc. se descartan salvo que el traductor también sea de dominio público.
- Ediciones escolares con notas o vocabulario (por ejemplo, de universidades estadounidenses) se descartan: sus anotaciones son de editores posteriores.
- Recomendaciones (sin `epub`): sin `portada` (es de la editorial y expone la IP del usuario) y con sinopsis escrita a mano.
