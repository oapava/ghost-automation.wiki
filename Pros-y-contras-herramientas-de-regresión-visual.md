# Análisis de Pruebas Visuales en la Plataforma Ghost (Versiones 5.9 y 4.5)

Durante las pruebas realizadas sobre la plataforma Ghost en las versiones 5.9 y 4.5, se utilizó Kraken para generar las imágenes y Pixelmatch para la comparación visual de las capturas. A continuación, se detallan los pros y contras de utilizar Pixelmatch en este contexto:

## Pros y Contras del Uso de Pixelmatch en las Pruebas Visuales

| **Pros**                                                                 | **Contras**                                                               |
|--------------------------------------------------------------------------|---------------------------------------------------------------------------|
| **Ligero y rápido**: Pixelmatch es una biblioteca minimalista que realiza comparaciones rápidas, lo que reduce el tiempo de ejecución de las pruebas visuales. | **Menos funcionalidades**: A diferencia de herramientas como BackstopJS, Pixelmatch no incluye características avanzadas como la integración nativa con navegadores o generación de reportes interactivos. |
| **Fácil integración**: Es sencillo de integrar con herramientas personalizadas o pipelines existentes, lo que lo hace flexible en diferentes contextos de pruebas. | **Configuración inicial manual**: La creación de scripts para manejar las comparaciones y generar reportes visuales requiere trabajo manual adicional. |
| **Control detallado sobre la lógica de comparación**: Permite ajustar los parámetros de sensibilidad, umbrales de diferencia y tolerancias para personalizar las pruebas según las necesidades del proyecto. | **Sin interfaz gráfica**: No ofrece una interfaz gráfica de usuario para la visualización de resultados, lo que puede hacer más complejo el análisis de diferencias visuales para equipos no técnicos. |
| **Compatible con Node.js**: Funciona bien en proyectos basados en Node.js, facilitando su integración con entornos como Kraken o cualquier herramienta de automatización. | **Falsos positivos**: Al igual que otras herramientas, puede generar falsos positivos debido a variaciones menores, como cambios en el anti-aliasing o en los bordes. |
| **Eficiente en uso de recursos**: Consume menos recursos que herramientas más completas, siendo ideal para proyectos con limitaciones de infraestructura. | **Requiere imágenes base bien mantenidas**: Al igual que otras herramientas de pruebas visuales, los cambios en la interfaz requieren actualizaciones constantes de las imágenes base para evitar resultados incorrectos. |
| **Open source y ampliamente usado**: Su popularidad garantiza acceso a una comunidad activa y a ejemplos de implementación. | **Limitado a comparaciones visuales**: No incluye funcionalidades como pruebas end-to-end completas ni validaciones de lógica de negocio. |

---

## Conclusión

El uso de Pixelmatch para la comparación de imágenes generadas por Kraken se destacó como una solución eficiente y flexible, especialmente en términos de tiempo de ejecución y facilidad de integración con pipelines personalizados. Aunque requiere un esfuerzo adicional para la configuración inicial y la visualización de resultados, su ligereza y precisión lo hacen ideal para proyectos donde se priorizan pruebas visuales rápidas y controladas. No obstante, el equipo debe considerar el mantenimiento regular de las imágenes base y complementar esta herramienta con otras soluciones para cubrir aspectos no visuales.

----

## Pros y Contras del Uso de Resemble.js en las Pruebas Visuales

| Pros de Resemble.js            |
|-------------------------------|
|Fácil Integración: Es fácil de integrar en proyectos de automatización, su API es sencilla y bien documentada.|
|Flexibilidad en Configuraciones: Ofrece opciones como ignoreColors, ignoreAntialiasing y ajustes para manejar imágenes grandes (largeImageThreshold), lo que permite adaptarlo a diferentes casos de uso.|
|Diferentes Tipos de Comparación: Puedes configurar el tipo de diferencia (errorType) para resaltar discrepancias específicas como cambios de posición (movement) o diferencias planas (flat).|
|Generación de Imágenes de Diferencia: Genera automáticamente imágenes de diferencia (diff images), lo que facilita la identificación visual de las discrepancias entre dos imágenes.|


| Contras de Resemble.js            |
|-------------------------------|
|No Incluye Visualización Avanzada: Resemble.js no ofrece una interfaz gráfica para gestionar y visualizar las comparaciones, todo depende de que el desarrollador implemente su propia solución.|
|Falta de Comparación Contextual: Solo analiza píxeles sin entender el contexto de los elementos en una imagen (como botones, texto o gráficos). Esto puede generar diferencias falsas si hay pequeños cambios visuales.|
|Sin Control Avanzado de Tolerancia: Aunque ofrece configuraciones básicas como setReturnEarlyThreshold, no permite un control granular sobre cómo se define la "diferencia aceptable" en términos más específicos (por ejemplo, ignorar ciertas áreas de la imagen basándose en reglas complejas).|
|Generación de Reporte: Aunque es sencillo implementar un reporte en HTML se deben realizar varios ajustes para que se vea de forma ordenada y de fácil lectura.|
|Validaciones de imagenes: No cuenta con opciones nativas para realizar validaciones de sobre las imagenes, nombres o validaciones a necesidades más especificas |

---


## Conclusión

El uso de Resemble JS permitió de forma completa ejecutar las pruebas de regresión visual y completar el ejercicio, esta herramienta es óptima y rápida para la comparación de imágenes, sin embargo se encontraron algunas oportunidades importantes en la optimización para pruebas bajo condiciones específicas donde hay que generar lógica adicional para acoplarlo a las pruebas, por ejemplo hacer un script específico para recorrer cada una de las carpetas internas de imágenes y realizar la comparación de forma adecuada.
