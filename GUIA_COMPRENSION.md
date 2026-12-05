# Guía para entender el proyecto

Esta guía sirve para estudiar el código y explicar qué hace. El proyecto utiliza un modelo de Watson ya preparado; aquí se desarrolla la aplicación que lo consulta y presenta sus resultados.

## 1. Qué hace la aplicación

Recibe una frase en inglés, obtiene una puntuación para cada una de las cinco emociones del ejercicio y muestra la que tiene la puntuación más alta.

Las claves que usa el programa son:

| Clave | Significado |
| --- | --- |
| `anger` | Ira |
| `disgust` | Asco |
| `fear` | Miedo |
| `joy` | Alegría |
| `sadness` | Tristeza |
| `dominant_emotion` | Nombre de la emoción con mayor puntuación |

El código no entrena un modelo nuevo. Envía el texto al modelo de Watson especificado en el laboratorio: `emotion_aggregated-workflow_lang_en_stock`.

## 2. Qué ocurre al pulsar el botón

| Paso | Qué sucede | Dónde está |
| --- | --- | --- |
| 1 | La página recoge la frase escrita en el cuadro de texto. | [mywebscript.js](static/mywebscript.js) |
| 2 | Envía una petición GET a `/emotionDetector`, con el parámetro `textToAnalyze`. | [mywebscript.js](static/mywebscript.js) |
| 3 | Flask lee ese parámetro y llama a `emotion_detector`. | [server.py](server.py) |
| 4 | La función hace una petición POST al servicio de Watson. | [emotion_detection.py](EmotionDetection/emotion_detection.py) |
| 5 | La función extrae las cinco puntuaciones y busca la mayor. | [emotion_detection.py](EmotionDetection/emotion_detection.py) |
| 6 | Flask prepara una frase con el resultado y la página la muestra. | [server.py](server.py) y [mywebscript.js](static/mywebscript.js) |

Hay dos peticiones distintas: el navegador consulta al servidor Flask mediante GET y el código Python consulta a Watson mediante POST.

También hay dos nombres que se parecen:

- `request`, importado de Flask, permite leer los datos que llegan desde el navegador.
- `requests`, la biblioteca de Python, permite enviar la consulta a Watson.

## 3. Entender la función principal

El código completo está en [EmotionDetection/emotion_detection.py](EmotionDetection/emotion_detection.py).

### Preparar el texto y la petición

```python
text = text_to_analyze.strip() if isinstance(text_to_analyze, str) else ""
payload = {"raw_document": {"text": text}}
```

Si la entrada es una cadena, `strip()` elimina los espacios del principio y del final. Una entrada formada solo por espacios queda vacía.

`payload` es un diccionario con la estructura que espera Watson. La frase va dentro de `raw_document`, en la clave `text`.

```python
response = requests.post(url, json=payload, headers=headers, timeout=30)
```

Esta línea envía la consulta. `url` es la dirección del servicio, `headers` indica el modelo y `json=payload` envía el texto en formato JSON. `timeout=30` configura los tiempos de espera de conexión y lectura, como explica la [documentación de Requests](https://requests.readthedocs.io/en/latest/user/advanced/#timeouts).

### Leer la respuesta

```python
prediction = json.loads(response.text)["emotionPredictions"][0]
scores = prediction["emotion"]
```

`response.text` contiene la respuesta como texto. `json.loads()` la convierte en estructuras de Python para poder consultar sus datos.

`emotionPredictions` contiene una lista de predicciones. `[0]` selecciona la primera, y `["emotion"]` permite llegar al diccionario de puntuaciones.

### Preparar el resultado y elegir la emoción dominante

```python
result = {name: scores[name] for name in names}
result["dominant_emotion"] = max(result, key=result.get)
```

La primera línea construye un diccionario con las cinco emociones indicadas en `names`.

La segunda busca la clave cuyo valor es mayor. `key=result.get` hace que `max()` compare las puntuaciones. La clave `dominant_emotion` se añade después de hacer esa comparación.

La documentación de [max()](https://docs.python.org/3.11/library/functions.html#max) indica que, en caso de empate, se devuelve el primer elemento encontrado. En este código es la primera de las emociones empatadas en el orden del diccionario. El proyecto no añade un criterio especial para los empates.

### Ver un resultado real

En la [prueba guardada de la tarea 3](submission/terminal/3b_formatted_output_test.txt), la frase `I am so happy I am doing this.` produjo:

```python
{
    "anger": 0.0043339236,
    "disgust": 0.00037549555,
    "fear": 0.0034732423,
    "joy": 0.9947189,
    "sadness": 0.012704818,
    "dominant_emotion": "joy"
}
```

La puntuación mayor es la de `joy`. Los números los devuelve Watson; el programa extrae esos valores y hace la comparación. Las pruebas no exigen que las puntuaciones sean siempre exactamente las mismas.

## 4. Entender el servidor y los errores

El archivo [server.py](server.py) tiene dos rutas:

| Ruta | Qué devuelve |
| --- | --- |
| `/` | La página HTML donde se introduce el texto. |
| `/emotionDetector` | El resultado del análisis o el mensaje de error. |

Esta línea lee el texto enviado desde la página:

```python
result = emotion_detector(request.args.get("textToAnalyze", ""))
```

Si no llega el parámetro `textToAnalyze`, se utiliza una cadena vacía.

### Qué pasa con una entrada vacía

En [emotion_detection.py](EmotionDetection/emotion_detection.py), el programa prepara un diccionario de error con las seis claves:

```python
invalid_result = dict.fromkeys(names + ("dominant_emotion",))
```

Al no indicar otro valor, `dict.fromkeys()` asigna `None` a todas ellas.

Después comprueba la respuesta de Watson:

```python
if response.status_code == 400:
    return invalid_result
```

En la [comprobación guardada](submission/terminal/7_error_handling_verification.txt), Watson devolvió HTTP 400 con el texto vacío.

El servidor comprueba entonces:

```python
if result["dominant_emotion"] is None:
    return "Invalid text! Please try again!"
```

`None` significa que no hay un resultado válido. Es distinto de una puntuación `0`, que sigue siendo un valor numérico.

### Qué pasa si falla el servicio

`response.raise_for_status()` produce una excepción ante otros errores HTTP. El bloque `except` también gestiona los errores de conexión y los problemas previstos al leer la respuesta.

En esta versión, esos fallos devuelven el mismo diccionario con valores `None`. Por eso la web muestra el mismo aviso tanto ante una entrada vacía como ante esos problemas del servicio. No distingue los motivos con mensajes diferentes.

## 5. Qué comprueban las pruebas

El archivo [test_emotion_detection.py](test_emotion_detection.py) contiene los cinco casos del ejercicio:

| Frase | Resultado esperado |
| --- | --- |
| I am glad this happened | `joy` |
| I am really mad about this | `anger` |
| I feel disgusted just hearing about this | `disgust` |
| I am so sad about this | `sadness` |
| I am really afraid that this will happen | `fear` |

Cada método de prueba llama a `check_emotion()`. Ese método consulta el analizador y utiliza `assertEqual()` para comparar la emoción dominante con la esperada. Así se evita repetir la misma comprobación en los cinco casos.

Estas pruebas consultan al servicio real de Watson. En la [ejecución final guardada](submission/terminal/final_tests.txt), las cinco pasaron.

Para ejecutarlas:

```bash
python3.11 test_emotion_detection.py
```

Para revisar el servidor con PyLint:

```bash
python3.11 -m pylint server.py
```

Las pruebas comprueban resultados concretos. PyLint revisa el código sin ejecutar el análisis de esas frases. Una nota de 10/10 en PyLint no garantiza por sí sola que la aplicación funcione correctamente en todos los casos.

## 6. Explicación breve para practicar

Este es un guion sobre el funcionamiento. Conviene repasarlo y expresarlo con palabras que comprendas:

> La aplicación recibe un texto en inglés y lo envía a un servicio de Watson que ya está preparado para detectar emociones. La función de Python recoge las puntuaciones de ira, asco, miedo, alegría y tristeza, y elige la mayor. Flask conecta esa función con la página web y presenta el resultado. También se comprueba la entrada vacía y se devuelve un mensaje de error cuando no hay un resultado válido. Las cinco frases del ejercicio se verifican con pruebas automáticas.

El guion describe el programa. El [apartado de apoyo utilizado](README.md#apoyo-utilizado) recoge cómo se preparó el proyecto.

## 7. Preguntas para comprobar tu comprensión

Intenta responder antes de leer la respuesta orientativa.

| Pregunta | Respuesta orientativa |
| --- | --- |
| ¿Qué parte del proyecto hace la detección de emociones? | El servicio de Watson. La función Python le envía el texto y organiza la respuesta. |
| ¿Qué contiene `payload`? | Un diccionario con el texto dentro de `raw_document`. |
| ¿Por qué se usa `json.loads()`? | Para convertir la respuesta de texto JSON en estructuras que Python pueda consultar. |
| ¿Qué hace `max(result, key=result.get)`? | Devuelve la clave que tiene la puntuación más alta. |
| ¿Para qué sirve Flask? | Para recibir las peticiones del navegador y devolver la página o el resultado. |
| ¿Qué diferencia hay entre GET y POST en este proyecto? | El navegador usa GET para consultar a Flask; Python usa POST para enviar el texto a Watson. |
| ¿Por qué se comprueba `dominant_emotion is None`? | Porque la función usa ese valor para indicar que no hay un resultado válido. |
| ¿Qué demuestran las cinco pruebas? | Que las cinco frases concretas obtuvieron la emoción esperada en esa ejecución. |
| ¿Qué no demuestra un 10/10 en PyLint? | No demuestra que el modelo acierte con cualquier frase ni sustituye las pruebas de funcionamiento. |

## 8. Recorrido de repaso

- [ ] Localizar la petición POST en `emotion_detection.py`.
- [ ] Seguir las claves de la respuesta hasta llegar a las puntuaciones.
- [ ] Explicar la diferencia entre `request` y `requests`.
- [ ] Probar una de las cinco frases del ejercicio en la web.
- [ ] Dejar la entrada vacía y comprobar el aviso.
- [ ] Ejecutar las cinco pruebas en Theia y leer el resultado.
- [ ] Explicar con tus propias palabras qué aporta cada archivo.

La documentación oficial utilizada está reunida en las [referencias del README](README.md#referencias-oficiales-consultadas).
