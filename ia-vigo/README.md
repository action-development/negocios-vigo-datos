# A qué negocios de Vigo recomienda la inteligencia artificial, por sector (2026)

Cuántos negocios nombran Gemini, la IA de Bing y el Modo IA de Google al pedirles una recomendación en 17 sectores de Vigo, y cuántos de ellos estaban entre las 20 primeras fichas de Google Maps. Datos agregados por sector, sin nombres de negocios.

**El análisis completo está en [actiondev.es/blog/como-aparecer-en-chatgpt](https://actiondev.es/blog/como-aparecer-en-chatgpt).**

## Lo que cuentan los datos

- Gemini nombró 117 negocios y **63 (54 %)** estaban entre las 20 primeras fichas de su sector. La IA de Bing nombró 99, y **58 (59 %)** estaban ahí. El Modo IA de Google nombró 115, y **81 (70 %)** estaban ahí.
- Entre las tres nombraron 233 negocios distintos y **solo 24 salieron en todas**; 159 salieron en una sola.
- Una hora después, Gemini repitió **84 de los 117**. En dentistas, uno de siete.
- De las 38 guías por sector que citó la IA de Bing, 23 enseñan la nota de Google.

## Archivo

| Columna | Qué es |
|:--|:--|
| `sector` | Tipo de negocio |
| `gemini_nombrados` | Negocios que nombró Gemini en la primera respuesta |
| `gemini_en_top20_maps` | De esos, cuántos estaban entre las 20 primeras fichas de Google Maps |
| `gemini_repiten_una_hora_despues` | De esos, cuántos volvió a nombrar una hora después |
| `bing_nombrados` | Negocios que nombró la IA de Bing |
| `bing_en_top20_maps` | De esos, cuántos estaban entre las 20 primeras fichas de Google Maps |
| `modo_ia_google_nombrados` | Negocios que nombró el Modo IA de Google |
| `modo_ia_google_en_top20_maps` | De esos, cuántos estaban entre las 20 primeras fichas de Google Maps |

`ia-recomienda-vigo-2026.csv`: UTF-8, separado por comas.

## Cómo se hizo

El 28 de diciembre de 2026 se preguntó «¿Qué … me recomiendas en Vigo?» para 17 tipos de negocio: a Gemini, en un chat temporal; a la IA de Bing, sin iniciar sesión, y al Modo IA de Google, sin iniciar sesión y con la ubicación en Vigo. Cada negocio se buscó entre las 20 primeras fichas de Google Maps de su sector, leídas esa misma mañana sin contar los anuncios. Las preguntas a Gemini se repitieron una hora después.

## Qué no dicen

- Es la foto de un día y de una pregunta por sector. Con otra pregunta, desde otro sitio o con historial, la respuesta cambia.
- Que un negocio salga en el mapa y en la IA no demuestra que lo uno cause lo otro.

## Licencia y cita

Elaboración propia. Licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

**Cómo citar:** Action Development, «Cómo aparecer en ChatGPT, Gemini y la IA de Google», 2026, https://actiondev.es/blog/como-aparecer-en-chatgpt

## Versiones

- **2026.2** (28 de diciembre de 2026): añade el Modo IA de Google.
- **2026.1** (28 de diciembre de 2026): Gemini y la IA de Bing.
