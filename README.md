# Olivar de la Sierra · Práctica UD3 (accesibilidad de una tienda online)

Nombre y apellidos: Javier Sarmiento Roldan

## Enlaces

- Repositorio: https://github.com/javsarrol02/tarea2-UD3-Disenio.git
- Página publicada (GitHub Pages):

## 1. Las 15 mejoras

Rellena una fila por cada mejora que apliques. En «Dónde» indica el fichero y el elemento (por ejemplo, `index.html`, etiqueta `<html>`). En «Por qué» explica el problema y a qué usuarios afecta, con tus palabras.

1. El primer error es que cuando navegas por teclado no ves el foco por donde estas navegando
2. Cuando hago zoom al 200 la pagina se queda igual por lo que no deja ver toda la pagina
3. Tema de contrastes con las letras de por ejemplo el menu y su fondo
4. El elemento <html> tiene que tener un atributo lang
5. Las imagenes deben tener texto alternativo 

| Nº | Dónde | Qué he cambiado | Criterio WCAG (nº y nivel) | Por qué (problema y a quién ayuda) |
|----|-------|-----------------|----------------------------|-------------------------------------|
| 1 |estilos.css | Quite *:focus{outline: none} y puse :focus-visible | 2.4.7 Focos visible (AA) | Cuando navegabas por teclado no sabias por donde estabas navegando |
| 2 | style.css | Cambie anchos fijos por max-width, Grid y media queries | Reajuste del texto (AA) | Al darle mucho zoom a la pantalla no cambiaba nada |
| 3 | index.html | Cambie en <title> document por olivar de la cierra |2.4.2 titulado de pagina (A) | Al no tener un titulo identificativo podrias no saber en que pafina esas si estas en otra pestaña y tambien ayuda a las personas que navegan con lector de pantalla|
| 4 | index.html | Cambie alt="logo.png" por "Olivar de la cierra, Ir a inicio" y añadi alt a las demas imagenes | 1.1.1 Contenido no textual (A) | Las imagenes no tenian un alt adecuado e incluso algunas no tenian directamente, ayuda a las personas que navegan con lecotres de pantalla |
| 5 | style.css | oscurecí Textos y bordes | 1.4.3 Contraste minimo (AA)/1.4.11 Contraxte no textual | El texto y los bordes no hacia el contraste suficiente para que una persona con dificultad visual pueda verlo correctamente |
| 6 | index.html | En <html> añadi lang = "es" | 3.1.1 idioma de la pagina (A) | Sin el idioma declarado las personas con lector de pantalla pueden leer los textos con pronunciacion inglesa|
| 7 | | | | |
| 8 | | | | |
| 9 | | | | |
| 10 | | | | |
| 11 | | | | |
| 12 | | | | |
| 13 | | | | |
| 14 | | | | |
| 15 | | | | |

## 2. Retos extra (opcional)

| Reto | Qué he hecho | Criterio WCAG | Por qué |
|------|--------------|---------------|---------|
| A | | | |
| B | | | |

## 3. Auditoría automática (antes y después)

Herramienta utilizada (axe DevTools, WAVE o Lighthouse):

- Resultado **antes** de mis cambios (nº de errores o puntuación):
- Resultado **después** de mis cambios:
- Problemas que la herramienta **no** detectó y que encontraste tú (indica cuáles y cómo los encontraste):

## 4. Pruebas manuales

(Marca con una X lo que has comprobado y anota qué has visto.)

- [ ] Recorrer la página solo con el teclado (Tab, Mayús+Tab, Enter y Espacio):
- [ ] Ampliar la página al 200 % y a 400 % (ancho equivalente de 320 px):
- [ ] Probar el formulario con errores (vacío y con un correo sin @):
- [ ] Escuchar la página con un lector de pantalla (Orca en Linux, NVDA en Windows) durante al menos un minuto:

## 5. Reflexión

1. ¿Qué mejora crees que beneficia a más tipos de usuarios? Razónalo:
2. ¿Por qué un `<div onclick="...">` no equivale a un `<button>`? Pon al menos tres diferencias:
3. ¿Qué no puede detectar una herramienta automática y por qué sigue siendo necesaria la revisión manual?
4. ¿Qué nivel de conformidad WCAG (A, AA o AAA) crees que cumple ahora la página? ¿Qué más comprobarías para afirmarlo?
