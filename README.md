# Final project

Aplicación de detección de emociones con Watson NLP y Flask, desarrollada para el proyecto final de IBM Skills Network.

Analiza `anger`, `disgust`, `fear`, `joy` y `sadness`, y devuelve la emoción con mayor puntuación en `dominant_emotion`. Se utiliza el modelo en inglés indicado por el laboratorio: `emotion_aggregated-workflow_lang_en_stock`.

## Ejecutar en Skills Network Theia

```bash
cd /home/project
git clone https://github.com/ven073/oaqjp-final-project-emb-ai.git final_project
cd final_project
python3.11 -m pip install -r requirements.txt
python3.11 server.py
```

Si la carpeta ya existe, entra directamente en ella. Abre **Skills Network Toolbox → Launch Application**, introduce **5000** y pulsa **Your Application**.

El servicio de Watson de este laboratorio debe utilizarse desde el entorno Theia de Skills Network. El proceso de Flask se ejecuta en `0.0.0.0:5000`; su disponibilidad depende de que el laboratorio y el servidor sigan activos.

## Comprobar el proyecto

```bash
python3.11 test_emotion_detection.py
python3.11 -m pylint server.py
python3.11 -m pylint EmotionDetection/emotion_detection.py test_emotion_detection.py
```

Validación realizada el **5 de diciembre de 2026** en Theia:

- Las cinco pruebas requeridas pasaron contra el servicio real de Watson.
- Se repitieron correctamente las cinco pruebas después de incorporar el manejo de errores.
- PyLint obtuvo **10,00/10** en `server.py` y en el análisis del módulo y las pruebas.
- La solicitud real con texto vacío devolvió **HTTP 400** y el analizador devolvió las seis claves con valor `None`.
- La interfaz mostró exactamente **Invalid text! Please try again!** para una entrada vacía.
- El ejemplo **I think I am having fun** mostró **joy** como emoción dominante.
- Los archivos originales `templates/index.html` y `static/mywebscript.js` se conservaron sin cambios.

## Entregables

Consulta [ENTREGA.md](ENTREGA.md) para localizar los enlaces, fragmentos de código, salidas de terminal y las **16 capturas** con los nombres indicados por el laboratorio.

Las versiones correspondientes a las tareas 2, 3 y 6 están conservadas en `submission/code`. El código definitivo se encuentra en `EmotionDetection` y `server.py`. Las evidencias son ejecuciones reales; las puntuaciones de Watson no están fijadas en el código.

## Referencias oficiales consultadas

1. [IBM Skills Network: repositorio original](https://github.com/ibm-developer-skills-network/oaqjp-final-project-emb-ai).
2. [Requests: solicitudes HTTP y respuestas JSON](https://requests.readthedocs.io/en/latest/user/quickstart/).
3. [Requests: tiempos de espera](https://requests.readthedocs.io/en/latest/user/advanced/#timeouts).
4. [Python 3.11: módulos y paquetes](https://docs.python.org/3.11/tutorial/modules.html).
5. [Python 3.11: JSON](https://docs.python.org/3.11/library/json.html).
6. [Python 3.11: unittest](https://docs.python.org/3.11/library/unittest.html).
7. [Python 3.11: unittest.mock](https://docs.python.org/3.11/library/unittest.mock.html).
8. [Flask: rutas, solicitudes y plantillas](https://flask.palletsprojects.com/en/stable/quickstart/).
9. [Flask: pruebas y cliente HTTP](https://flask.palletsprojects.com/en/stable/testing/).
10. [PyLint: ejecución del análisis](https://pylint.readthedocs.io/en/stable/user_guide/usage/run.html).
11. [Python: guía de estilo PEP 8](https://peps.python.org/pep-0008/).

Se mantiene la licencia Apache 2.0 del repositorio original.
