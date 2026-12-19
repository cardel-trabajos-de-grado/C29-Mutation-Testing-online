# Mutation Testing Online

Aplicación web sencilla para correr pruebas de mutación sobre código Python desde el navegador, sin instalar nada.

| | |
|---|---|
| Trabajo de grado | Análisis de pruebas de mutación para pruebas de software en aplicaciones Python |
| Autor | Jorge Steven Reyes Londoño |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2021 |
| Repositorios del trabajo | [C29-Mutation-Testing-online](https://github.com/cardel-trabajos-de-grado/C29-Mutation-Testing-online) (aplicación web) |
| Repositorio original | [greyngs/Mutation-Testing-online](https://github.com/greyngs/Mutation-Testing-online) |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C29-mutacion-web/ |

![Ejemplo de uso](readme_media/example.gif)

El autor publicó también un [ejemplo de uso en Google Drive](https://drive.google.com/file/d/1ihS54dunQV2FBTD0kDs0F3GK_4KeFM1G/view), que pide permiso de acceso.

## De qué trata

¿Hasta cuándo probar, qué probar y cómo medir la eficacia de las pruebas? El trabajo parte de esas preguntas y evalúa la prueba de mutación en un caso de estudio en Python. Como las herramientas que revisó el autor no tenían interfaz gráfica, construyó este prototipo. Lo usó con un grupo de desarrolladores y estudiantes.

El artículo de [Wikipedia](https://en.wikipedia.org/wiki/Mutation_testing) que cita el autor define así la técnica:

> **Mutation testing** (or *mutation analysis* or *program mutation*) is used to design new software tests and evaluate the quality of existing software tests. Mutation testing involves modifying a program in small ways. Each mutated version is called a *mutant* and tests detect and reject mutants by causing the behavior of the original version to differ from the mutant. This is called *killing* the mutant. Test suites are measured by the percentage of mutants that they kill. New tests can be designed to kill additional mutants. Mutants are based on well-defined *mutation operators* that either mimic typical programming errors (such as using the wrong operator or variable name) or force the creation of valuable tests (such as dividing each expression by zero). The purpose is to help the tester develop effective tests or locate weaknesses in the test data used for the program or in sections of the code that are seldom or never accessed during execution. Mutation testing is a form of white-box testing.

## Cómo funciona

El usuario sube dos archivos, el código (`Target`) y sus pruebas con `unittest` (`Test`). La aplicación comprueba que el segundo importe al primero con `from <módulo>` y ejecuta [MutPy](https://github.com/greyngs/mutpy), que aplica los cambios sobre el árbol sintáctico del programa. Al terminar muestra un reporte HTML y otro de texto, y ambos se pueden descargar.

Las opciones del formulario son el factor de tiempo límite, desactivar la salida estándar y los operadores de mutación: 20 normales y 7 experimentales.

| Ruta | Contenido |
|---|---|
| `/` | Formulario y ejecución |
| `/html_report`, `/txt_report` | Reportes de la última ejecución |
| `/download_html`, `/download_txt` | Descarga de los reportes |
| `/operators` | Lista de operadores de mutación |
| `/info` | Explicación de la técnica y ejemplo de uso |
| `/example_files` | Archivos de ejemplo |

## Tecnologías

Python, Flask 2.0.1, MutPy 0.6.1, Bootstrap y gunicorn. Se desplegó en Heroku.

## Estructura del repositorio

```
app.py           rutas y llamada a MutPy
templates/       páginas y último reporte HTML
files_test/      últimos archivos subidos
txt_report/      último reporte de texto
zips/            reporte HTML comprimido
example_files/   archivos de ejemplo
```

## Cómo ejecutarlo

Los pasos salen del código y no se volvieron a probar. La aplicación usa rutas relativas y se inicia desde la raíz del repositorio.

```bash
pip install -r requirements.txt
python app.py
```

## Resultados

Las cifras vienen del documento del trabajo, en la versión corregida de noviembre de 2021. Siete personas escribieron pruebas unitarias, corrieron la prueba de mutación y las mejoraron con lo que observaron.

| Promedio de los participantes | Antes | Después |
|---|---|---|
| Puntaje de mutación | 82,7 % | 88,7 % |
| Cobertura | 54,2 % | 88,8 % |

En tres participantes el puntaje de mutación bajó. El documento lo atribuye a que sus nuevas pruebas cubrían más código y aparecieron más mutantes. En la encuesta de usabilidad, la herramienta superó el umbral en nueve de las diez heurísticas de Nielsen. Falló la ayuda ante errores, y el autor agregó avisos en la interfaz.

El caso de estudio fue un programa que busca rutas en un laberinto con el algoritmo A*. Con 500 casos de prueba, la ejecución tardó casi seis minutos.

## Limitaciones

- El autor advierte que algunos operadores no funcionan bien y detienen la aplicación, quizá por la versión de MutPy instalada en Heroku.
- Las pruebas solo pueden usar las librerías instaladas en el servidor. El autor dejó como trabajo futuro que cada usuario instale las suyas.
- Los archivos y reportes se guardan en carpetas comunes, y cada ejecución borra la anterior, incluso si es de otra persona.
- El código subido se ejecuta en el servidor sin aislamiento.

## Licencia

El repositorio no declara licencia.
