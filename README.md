# Detección de emociones en textos

## ¿De qué va este proyecto?

La idea de este proyecto es bastante sencilla. Tenemos una página web en la que podemos escribir una frase en inglés y comprobar qué emoción predomina en ella.

Por ejemplo, si escribimos `I am very happy today`, lo normal sería que la aplicación identificara la alegría como la emoción principal.

El programa analiza cinco emociones:

- **Anger:** ira o enfado.
- **Disgust:** asco.
- **Fear:** miedo.
- **Joy:** alegría.
- **Sadness:** tristeza.

La aplicación muestra la puntuación de cada emoción y nos dice cuál ha obtenido el valor más alto. Eso no significa que pueda saber realmente cómo se siente una persona, sino que interpreta el texto que hemos escrito.

El nombre del proyecto es `Final project` y está desarrollado utilizando Python, Flask y Watson NLP.

## ¿Qué herramientas se utilizan?

| Herramienta | ¿Para qué sirve? |
|---|---|
| Python | Para organizar los datos y trabajar con los resultados. |
| Flask | Para conectar la página web con el código de Python. |
| Watson NLP | Para analizar el texto y obtener las puntuaciones de las emociones. |
| Requests | Para enviar las peticiones al servicio de Watson. |
| JSON | Es el formato en el que recibimos los datos del servicio. |
| Unittest | Para comprobar que el programa devuelve los resultados esperados. |
| PyLint | Para revisar la calidad del código y detectar posibles problemas. |

## ¿Cómo funciona todo esto?

Aunque intervienen varias herramientas, el proceso es bastante fácil de seguir:

1. Escribimos una frase en inglés en el cuadro de texto de la página.
2. Al pulsar el botón, la página envía la frase al servidor Flask.
3. Flask llama a la función `emotion_detector`.
4. Esta función envía el texto a Watson para que lo analice.
5. Watson devuelve las puntuaciones de las cinco emociones.
6. Python compara las puntuaciones y selecciona la mayor.
7. Finalmente, vemos los resultados en la página web.

Una cosa que conviene entender es que se hacen dos peticiones diferentes. La página utiliza una petición `GET` para comunicarse con Flask, mientras que Python utiliza una petición `POST` para enviar el texto a Watson.

En otras palabras, la página pide un resultado al servidor y el servidor se encarga de solicitar el análisis a Watson.

## Los archivos del proyecto

Cada archivo tiene una tarea distinta. Esto permite tener el código más organizado y facilita encontrar las cosas cuando necesitamos revisarlas.

| Archivo | ¿Qué hace? |
|---|---|
| `emotion_detection.py` | Envía el texto a Watson, recoge las puntuaciones y busca la emoción principal. |
| `__init__.py` | Permite importar la función desde el paquete `EmotionDetection`. |
| `server.py` | Recibe las peticiones de la página y prepara la respuesta que verá el usuario. |
| `test_emotion_detection.py` | Comprueba si el programa devuelve la emoción esperada en cinco ejemplos. |
| `index.html` | Contiene la estructura de la página web. |
| `mywebscript.js` | Se encarga de enviar el texto al servidor y mostrar el resultado. |

La carpeta `EmotionDetection` agrupa el código relacionado con el análisis de emociones. De esta manera podemos utilizar la función desde otros archivos sin tener que copiarla cada vez.

## La parte principal del programa

La función `emotion_detector` es la que se encarga de gestionar el análisis.

Lo primero que hace es recibir el texto y quitar los espacios que pueda tener al principio o al final. Después prepara los datos en el formato que necesita Watson y envía la petición.

En esa petición se utiliza `timeout=30`. Esto establece tiempos de espera de conexión y lectura de 30 segundos, en lugar de dejar que el programa espere indefinidamente. No significa necesariamente que toda la operación tenga un límite total de 30 segundos.

Watson devuelve la información en formato JSON. Para poder trabajar con ella desde Python se utiliza `json.loads()`, que convierte ese texto JSON en estructuras de datos de Python.

Después se accede a `emotionPredictions`, se selecciona la primera predicción y se recuperan las puntuaciones.

### ¿Cómo sabemos cuál es la emoción principal?

Estas son las dos líneas que se encargan de hacerlo:

```python
result = {name: scores[name] for name in names}
result["dominant_emotion"] = max(result, key=result.get)
```

La primera línea crea un diccionario con las cinco emociones y sus respectivas puntuaciones.

Un diccionario en Python nos permite guardar información asociando un nombre a un valor. En este caso, el nombre es la emoción y el valor es su puntuación.

La segunda línea utiliza `max()` para buscar la puntuación más alta y guarda el nombre de esa emoción en `dominant_emotion`.

Si dos emociones tienen exactamente la misma puntuación máxima, se selecciona la primera que aparece en el diccionario.

### Un ejemplo

En la prueba guardada de la tarea 3 se utilizó esta frase:

```text
I am so happy I am doing this.
```

La emoción principal fue `joy`, con una puntuación de `0.9947189`.

Los nombres que utiliza el programa para devolver los resultados son:

- `anger`
- `disgust`
- `fear`
- `joy`
- `sadness`
- `dominant_emotion`

Los mantenemos en inglés porque son las claves que utiliza el código.

## ¿Qué pasa si algo sale mal?

No siempre vamos a escribir una frase válida. Por ejemplo, podemos pulsar el botón sin haber escrito nada.

En la comprobación guardada con el cuadro de texto vacío, Watson devolvió un error HTTP 400. En ese caso, el programa devolvió las seis claves con el valor `None` y la página mostró este mensaje:

```text
Invalid text! Please try again!
```

Básicamente, nos está diciendo que el texto no es válido y que debemos intentarlo otra vez.

Es importante no confundir `None` con `0`. Un cero es una puntuación numérica, mientras que `None` indica que no tenemos un resultado válido.

El programa también contempla posibles problemas de conexión y de lectura de la respuesta.

Por ahora, estos errores muestran el mismo mensaje que una entrada vacía, así que desde la página no podemos saber exactamente qué ha fallado. Es un aspecto que se podría mejorar más adelante.

## ¿Cómo se comprueba que funciona?

Para no tener que comprobar todas las frases manualmente, se utiliza el archivo `test_emotion_detection.py`.

Las pruebas consisten en enviar una frase al servicio y comparar la emoción principal que devuelve con la que esperamos obtener.

| Frase utilizada | Resultado esperado |
|---|---|
| I am glad this happened | joy |
| I am really mad about this | anger |
| I feel disgusted just hearing about this | disgust |
| I am so sad about this | sadness |
| I am really afraid that this will happen | fear |

Para hacer estas comparaciones se utiliza `assertEqual()`, que comprueba si dos valores son iguales.

Según la ejecución guardada del 5 de diciembre de 2026, las cinco pruebas se completaron correctamente.

### Revisión del código con PyLint

También se revisó el archivo `server.py` utilizando PyLint. En la salida guardada se obtuvo una puntuación de **10,00/10**.

PyLint sirve para detectar posibles errores, problemas de estilo y otras cuestiones relacionadas con la calidad del código.

Hay que tener en cuenta que las pruebas automáticas y PyLint no hacen lo mismo. Las primeras comprueban resultados concretos y PyLint revisa el código sin ejecutar esas frases.

Tener un 10/10 no significa que el programa vaya a funcionar perfectamente con cualquier frase o situación.

## ¿Cómo puedo poner en marcha la aplicación?

El proyecto está pensado para ejecutarse en el entorno Theia de Skills Network. Partiendo de que ya tenemos preparada la carpeta del proyecto, estos son los pasos.

### 1. Entrar en la carpeta del proyecto

Abrimos una terminal y escribimos:

```bash
cd /home/project/final_project
```

El comando `cd` sirve para movernos de una carpeta a otra.

### 2. Instalar lo necesario

```bash
python3.11 -m pip install -r requirements.txt
```

Este comando instala las librerías que aparecen en el archivo `requirements.txt`, para no tener que instalarlas una por una.

### 3. Arrancar el servidor

```bash
python3.11 server.py
```

Con esto ponemos en marcha el servidor Flask. Conviene dejar esta terminal abierta mientras utilizamos la aplicación.

### 4. Abrir la página web

Dentro del entorno de Skills Network:

1. Abrimos `Skills Network Toolbox`.
2. Seleccionamos `Launch Application`.
3. Introducimos el puerto `5000`.
4. Pulsamos `Your Application`.

Debería abrirse la página donde podemos introducir el texto.

### 5. Probar una frase

Podemos empezar escribiendo algo sencillo, como:

```text
I think I am having fun
```

Después pulsamos el botón `Run Sentiment Analysis` y comprobamos las puntuaciones y la emoción principal.

Aunque el botón se llama así en la plantilla original, lo que estamos haciendo concretamente es un análisis de emociones.

La aplicación estará disponible mientras el laboratorio y el servidor sigan activos.

## Cómo ejecutar las comprobaciones

Podemos abrir otra terminal y situarnos en la carpeta del proyecto para lanzar las pruebas sin cerrar el servidor.

Para ejecutar las pruebas automáticas:

```bash
python3.11 test_emotion_detection.py
```

Para revisar el código del servidor:

```bash
python3.11 -m pylint server.py
```

Son dos comandos diferentes porque cada uno comprueba una cosa distinta.

## En resumen

La aplicación recoge una frase en inglés, se la envía a Watson y recibe cinco puntuaciones. Python compara esos valores para saber cuál es la emoción que más destaca y Flask se encarga de mostrar el resultado en la página web.

Si no se obtiene una respuesta válida, aparece un mensaje de error. También tenemos unas pruebas automáticas para comprobar los cinco ejemplos del ejercicio y una herramienta para revisar el código.

Lo interesante de este proyecto es que permite entender cómo una página web, un programa en Python y un servicio externo pueden trabajar juntos sin necesidad de desarrollar desde cero un sistema de análisis de emociones.

## Documentación de consulta

Estos enlaces sirven para ampliar las explicaciones anteriores:

- [Repositorio original del ejercicio de IBM](https://github.com/ibm-developer-skills-network/emb-ai-in-python-final-project)
- [Módulos y paquetes de Python](https://docs.python.org/3/tutorial/modules.html)
- [Diccionarios en Python](https://docs.python.org/3/tutorial/datastructures.html#dictionaries)
- [Función max()](https://docs.python.org/3/library/functions.html#max)
- [Módulo JSON](https://docs.python.org/3/library/json.html)
- [Guía básica de Requests](https://requests.readthedocs.io/en/latest/user/quickstart/)
- [Tiempos de espera en Requests](https://requests.readthedocs.io/en/latest/user/advanced/#timeouts)
- [Documentación de Flask](https://flask.palletsprojects.com/en/stable/quickstart/)
- [Pruebas con unittest](https://docs.python.org/3/library/unittest.html)
- [Documentación de PyLint](https://pylint.readthedocs.io/)
- [Códigos de respuesta HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
