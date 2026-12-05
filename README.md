# DATA / FLOW · Letras y permanencia en el Top 200 de Spotify Colombia

**[▶ Ver el informe en línea](https://andres-beleno.github.io/data-flow-spotify/)** · [PDF](Informe_tecnico_v1.4.pdf)

¿Las canciones urbanas con contenido sexual explícito o con referencias a lugares colombianos **se quedan más tiempo** en el Top 200 semanal de Spotify Colombia?

Proyecto 3 de **Estadística Industrial** (Universidad del Magdalena, 2026-II), con el profesor Enrique J. De La Hoz Domínguez.
Equipo: Mauricio Serrano, Andrés Beleño y Carlos Cadena.

## Diseño

- **Muestra estratificada** por cohorte de ingreso (2023, 2024 y 2025): 60 canciones, 20 por año, con semillas fijas y reproducibles.
- **Desenlace:** permanecer cuatro semanas seguidas en el Top 200 (historial semanal de Kworb).
- **Instrumento:** un modelo de lenguaje codifica cada letra con un libro de códigos y un *prompt* congelado. Se comparó con un segundo modelo (kappa de Cohen 0,77 para contenido sexual y 1,00 para geografía) y la validación con codificadores humanos está en curso.
- **Análisis:** prueba exacta de Fisher, odds ratios con IC95 exactos, regresión logística de Firth ajustada por posición de ingreso, Mantel-Haenszel, análisis de poder y *bootstrap* por artista.

## Hallazgos

- El 70 % de las canciones tiene contenido sexual explícito, y eso **no** se asoció con permanecer (OR 1,62; IC95 0,35–7,32).
- Lo que sí se asoció fue **entrar más arriba**: cada 50 puestos más abajo, las odds de permanecer se multiplican por 0,60 (IC95 0,37–0,93).
- El estudio solo tenía poder para detectar efectos muy grandes, así que los resultados nulos **no** demuestran ausencia de relación. El informe lo discute en detalle.

## Contenido

| Archivo | Qué es |
|---|---|
| `index.html` | Visor del informe con resumen y las 12 páginas |
| `Informe_tecnico_v1.4.pdf` | Informe técnico completo |
| `paginas/` | Páginas del informe en imagen |

El repositorio no contiene letras de canciones: solo datos derivados (conteos, tasas y categorías).

---
Andrés Beleño · Ingeniería Industrial · Universidad del Magdalena
