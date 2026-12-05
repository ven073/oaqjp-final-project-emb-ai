# Entrega del proyecto final

Nombre del proyecto: **Final project**.

Para repasar el funcionamiento antes de preparar la entrega, utiliza la [guía de comprensión](GUIA_COMPRENSION.md). El [README](README.md#apoyo-utilizado) detalla el apoyo de ChatGPT utilizado en la preparación del trabajo.

## Enlaces solicitados

- Tarea 1: [README.md](https://github.com/ven073/oaqjp-final-project-emb-ai/blob/main/README.md).
- Tarea 4, actividad 1: [EmotionDetection/__init__.py](https://github.com/ven073/oaqjp-final-project-emb-ai/blob/main/EmotionDetection/__init__.py).

## Opción 1: evaluación por IA

Copia el contenido de cada archivo de texto en el campo que tenga el mismo número. En las tareas 1 y 4a se entrega la URL indicada. En 6b y 7c se suben las imágenes PNG.

| Campo | Contenido | Archivo preparado | Captura para la opción 2 |
| --- | --- | --- | --- |
| 1 | URL del README | [Abrir](submission/1_readme_url.txt) | [1_folder_structure.png](submission/screenshots/1_folder_structure.png) |
| 2a | Función inicial | [Abrir](submission/code/2a_emotion_detection.txt) | [2a_emotion_detection.png](submission/screenshots/2a_emotion_detection.png) |
| 2b | Importación y prueba inicial | [Abrir](submission/terminal/2b_application_creation.txt) | [2b_application_creation.png](submission/screenshots/2b_application_creation.png) |
| 3a | Función con formato de salida | [Abrir](submission/code/3a_output_formatting.txt) | [3a_output_formatting.png](submission/screenshots/3a_output_formatting.png) |
| 3b | Comprobación de joy | [Abrir](submission/terminal/3b_formatted_output_test.txt) | [3b_formatted_output_test.png](submission/screenshots/3b_formatted_output_test.png) |
| 4a | URL de __init__.py | [Abrir](submission/4a_packaging_url.txt) | [4a_packaging.png](submission/screenshots/4a_packaging.png) |
| 4b | Importación del paquete y comprobación de anger | [Abrir](submission/terminal/4b_packaging_test.txt) | [4b_packaging_test.png](submission/screenshots/4b_packaging_test.png) |
| 5a | Cinco pruebas unitarias | [Abrir](submission/code/5a_unit_testing.txt) | [5a_unit_testing.png](submission/screenshots/5a_unit_testing.png) |
| 5b | Resultado de las pruebas | [Abrir](submission/terminal/5b_unit_testing_result.txt) | [5b_unit_testing_result.png](submission/screenshots/5b_unit_testing_result.png) |
| 6a | Servidor Flask | [Abrir](submission/code/6a_server.txt) | [6a_server.png](submission/screenshots/6a_server.png) |
| 6b | Prueba de la aplicación | [Abrir](submission/screenshots/6b_deployment_test.png) | [6b_deployment_test.png](submission/screenshots/6b_deployment_test.png) |
| 7a | Función con manejo de HTTP 400 | [Abrir](submission/code/7a_error_handling_function.txt) | [7a_error_handling_function.png](submission/screenshots/7a_error_handling_function.png) |
| 7b | Servidor con manejo de entrada vacía | [Abrir](submission/code/7b_error_handling_server.txt) | [7b_error_handling_server.png](submission/screenshots/7b_error_handling_server.png) |
| 7c | Mensaje de error en la interfaz | [Abrir](submission/screenshots/7c_error_handling_interface.png) | [7c_error_handling_interface.png](submission/screenshots/7c_error_handling_interface.png) |
| 8a | Servidor final con docstrings | [Abrir](submission/code/8a_server_modified.txt) | [8a_server_modified.png](submission/screenshots/8a_server_modified.png) |
| 8b | PyLint 10/10 | [Abrir](submission/terminal/8b_static_code_analysis.txt) | [8b_static_code_analysis.png](submission/screenshots/8b_static_code_analysis.png) |

## Opción 2: evaluación por pares

Las **16 imágenes** se encuentran en [submission/screenshots](submission/screenshots), con los nombres exactos solicitados. Descarga el repositorio mediante **Code → Download ZIP** para obtenerlas todas juntas.

## Verificación final

- [Cinco pruebas repetidas sobre el código final](submission/terminal/final_tests.txt).
- [Análisis de calidad del módulo y de las pruebas](submission/terminal/final_module_pylint.txt).
- [Comprobación real de HTTP 400 y de las seis claves con valores None](submission/terminal/7_error_handling_verification.txt).

Las evidencias de las tareas 2 y 3 corresponden a las versiones solicitadas en esos pasos. La función definitiva incluye el manejo de errores de la tarea 7. El servidor de la tarea 8 conserva ese manejo de errores y los docstrings.

La preparación de estos archivos no equivale por sí sola a una calificación en Coursera: el evaluador debe recibir los entregables a través de la opción de envío elegida.
