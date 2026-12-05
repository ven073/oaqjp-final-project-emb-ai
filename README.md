# Final project

Esta aplicación recibe un texto en inglés y muestra las puntuaciones de cinco emociones: ira, asco, miedo, alegría y tristeza. También indica cuál tiene la puntuación más alta.

El análisis lo hace un modelo ya preparado de **Watson NLP**. El código de este proyecto se encarga de enviarle el texto, organizar su respuesta y mostrarla en una página web con Flask.

## Probar la aplicación

En el entorno Theia de Skills Network:

```bash
cd /home/project
git clone https://github.com/ven073/oaqjp-final-project-emb-ai.git final_project
cd final_project
python3.11 -m pip install -r requirements.txt
python3.11 server.py
```

Si ya tienes la carpeta `final_project`, entra en ella y ejecuta el servidor.

Después abre **Skills Network Toolbox → Launch Application**, escribe **5000** y pulsa **Your Application**. En la web, introduce `I think I am having fun` y pulsa **Run Sentiment Analysis**.

La aplicación usa el servicio de Watson indicado por el laboratorio y debe ejecutarse desde Theia. La web estará disponible mientras sigan activos el laboratorio y el proceso del servidor.

## Qué hace cada archivo

| Archivo | Para qué sirve |
| --- | --- |
| [emotion_detection.py](EmotionDetection/emotion_detection.py) | Envía el texto a Watson y devuelve las cinco puntuaciones y la emoción dominante. |
| [__init__.py](EmotionDetection/__init__.py) | Importa el módulo dentro del paquete `EmotionDetection`. |
| [server.py](server.py) | Recibe las peticiones de la web y prepara el resultado que se muestra. |
| [test_emotion_detection.py](test_emotion_detection.py) | Comprueba las cinco frases y emociones que pide el ejercicio. |
| [index.html](templates/index.html) y [mywebscript.js](static/mywebscript.js) | Son la interfaz que proporciona el repositorio original. |

Las claves de la respuesta mantienen los nombres que pide el laboratorio: `anger`, `disgust`, `fear`, `joy`, `sadness` y `dominant_emotion`.

## Comprobar el funcionamiento

```bash
python3.11 test_emotion_detection.py
python3.11 -m pylint server.py
python3.11 -m pylint EmotionDetection/emotion_detection.py test_emotion_detection.py
```

En la ejecución guardada del **5 de diciembre de 2026**:

- Pasaron las cinco pruebas con el servicio real de Watson, también después de añadir el manejo de errores.
- PyLint dio **10,00/10** en el servidor y en el análisis del módulo y las pruebas.
- Watson respondió con **HTTP 400** al recibir texto vacío. La función devolvió las seis claves con valor `None` y la web mostró `Invalid text! Please try again!`.

Puedes consultar las [pruebas guardadas](submission/terminal/final_tests.txt), la [salida de PyLint](submission/terminal/8b_static_code_analysis.txt) y la [comprobación de entrada vacía](submission/terminal/7_error_handling_verification.txt). Estos resultados corresponden a esas ejecuciones.

## Entenderlo y preparar la entrega

La [guía de comprensión](GUIA_COMPRENSION.md) explica el recorrido del texto, las partes principales del código y las preguntas que conviene saber responder.

En [ENTREGA.md](ENTREGA.md) están los enlaces y archivos de cada apartado. Las **16 capturas** se encuentran en [submission/screenshots](submission/screenshots). Las versiones de los pasos intermedios se conservan en [submission/code](submission/code); el código final está en `EmotionDetection` y `server.py`.

## Apoyo utilizado

En la preparación de este proyecto se utilizó **ChatGPT** para generar y revisar el código, organizar la documentación y ejecutar las comprobaciones del laboratorio mediante herramientas. Las capturas y salidas guardadas proceden de ejecuciones reales.

Esta guía está pensada para revisar y comprender el trabajo antes de utilizarlo en una entrega. La ayuda recibida debe declararse de acuerdo con las condiciones del curso.

## Referencias oficiales consultadas

1. [IBM Skills Network: repositorio original](https://github.com/ibm-developer-skills-network/oaqjp-final-project-emb-ai).
2. [Requests: solicitudes HTTP y respuestas JSON](https://requests.readthedocs.io/en/latest/user/quickstart/).
3. [Requests: tiempos de espera](https://requests.readthedocs.io/en/latest/user/advanced/#timeouts).
4. [Python 3.11: módulos y paquetes](https://docs.python.org/3.11/tutorial/modules.html).
5. [Python 3.11: JSON](https://docs.python.org/3.11/library/json.html).
6. [Python 3.11: unittest](https://docs.python.org/3.11/library/unittest.html).
7. [Python 3.11: max y otras funciones incorporadas](https://docs.python.org/3.11/library/functions.html#max).
8. [Flask: rutas, solicitudes y plantillas](https://flask.palletsprojects.com/en/stable/quickstart/).
9. [Flask: pruebas y cliente HTTP](https://flask.palletsprojects.com/en/stable/testing/).
10. [PyLint: ejecución del análisis](https://pylint.readthedocs.io/en/stable/user_guide/usage/run.html).
11. [Python: guía de estilo PEP 8](https://peps.python.org/pep-0008/).

Se mantiene la licencia Apache 2.0 del repositorio original.
