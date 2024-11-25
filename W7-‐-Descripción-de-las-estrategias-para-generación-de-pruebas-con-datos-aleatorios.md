# Estrategias de Datos Utilizadas en las Pruebas

Se usaron tres estrategias en todos los escenarios planteados para verificar el comportamiento con diferentes ingresos de datos:

## 1. Pool de datos a-priori
Para usar esta estrategia de generación de datos, primero generamos el pool de datos antes de la ejecución de la prueba, definiendo un esquema particular para que se utilicen en los distintos escenarios datos válidos, inválidos y de extremo. Posteriormente, estos datos se cargaron en las suites de pruebas como una base de datos en los **fixtures** de Cypress. 

Los escenarios que utilizaron esta técnica accedían a los datos a través del comando `cy.fixture` de Cypress, empleando los valores de un esquema predefinido para los distintos casos de prueba.

### Beneficios:
- Garantiza datos altamente específicos y coherentes con los escenarios de prueba.
- Permite una evaluación precisa de funcionalidades críticas.
- Facilita la replicabilidad y depuración al emplear conjuntos de datos constantes.

### Contras:
- Requiere un esfuerzo significativo en la preparación de datos.
- Limita la exploración, ya que solo prueba casos definidos previamente.
- Menos adecuado para encontrar defectos inesperados o casos extremos.

---

## 2. Pool de datos pseudo-aleatorios dinámicos
En esta estrategia, utilizamos la API de **Mockaroo** para generar datos durante la ejecución de la prueba de manera equiprobable, basada en una heurística determinística y esquemas predefinidos. Estos esquemas incluyen condiciones mínimas y restricciones que aseguran que los datos generados se ajusten al contexto de la prueba. Los escenarios que emplearon esta estrategia realizaban una petición `GET` a la API de Mockaroo para consumir datos generados dinámicamente.

### Beneficios:
- Introduce variabilidad controlada, ampliando la cobertura de pruebas.
- Permite la automatización de la generación de datos mediante herramientas como Mockaroo.
- Es útil para validar que el sistema puede manejar diferentes combinaciones de datos válidos sin errores.

### Contras:
- Depende de la calidad de los esquemas predefinidos; configuraciones incorrectas podrían generar datos irrelevantes.
- Aumenta la complejidad de la configuración inicial.
- Puede dificultar la depuración, ya que los datos generados no son completamente predecibles.

---

## 3. Aleatorios

Para los datos completamente aleatorios, utilizamos la librería **Faker**. Esta herramienta genera datos al azar en tiempo de ejecución, proporcionando valores únicos para cada prueba y no requiere de un contexto específico. 

**Faker** es ideal para probar la robustez del sistema ante entradas impredecibles, ya que simula escenarios realistas donde los usuarios podrían proporcionar información no estándar. Aunque no garantiza la coherencia como los datos a-priori, es especialmente útil para descubrir errores en validaciones y manejar datos inesperados.


### Beneficios:
- Simula escenarios realistas y no controlados, similares al uso en producción.
- Útil para descubrir fallos en validaciones y manejo de datos inesperados.
- Facilita la creación rápida de pruebas con variabilidad, usando librerías como Faker.

### Contras:
- Los datos generados pueden no ser consistentes entre ejecuciones, complicando la replicación de errores.
- Puede producir valores irrelevantes o no válidos que no reflejan escenarios reales de uso.
- Requiere configuraciones adicionales para evitar inconsistencias o datos inútiles.

---

# Problemas Durante la Ejecución

El problema identificado durante la ejecución de las pruebas en Cypress radica en el **alto consumo de memoria** que genera la suite. Esto resulta en la interrupción del proceso antes de completar los 120 escenarios previstos. Este comportamiento sugiere una acumulación excesiva de recursos durante la ejecución, como datos temporales, capturas de pantalla o videos, lo que excede la capacidad del sistema para gestionarlos eficientemente. 

Esta situación no solo afecta la continuidad del proceso de pruebas, sino que también impide obtener resultados consistentes, ya que los logs y registros esenciales se pierden debido al fallo crítico del sistema. Este inconveniente representa un riesgo significativo para la validación del software, limitando la cobertura de pruebas y dificultando la identificación de posibles defectos en escenarios de gran escala.

---

# Conclusión

El uso de estrategias de datos combinadas maximiza la cobertura de pruebas al proporcionar un equilibrio entre control, variabilidad y exploración de escenarios. Para Ghost, donde se manejan configuraciones dinámicas como etiquetas, páginas y contenido embebido, estas estrategias son esenciales para identificar defectos tanto funcionales como de usabilidad.

Cypress, por su parte, se adapta bien al ecosistema de Ghost gracias a su enfoque interactivo y su capacidad para trabajar con dinámicas de UI/UX modernas. Sin embargo, es crucial abordar su alto consumo de recursos para grandes volúmenes de pruebas, implementando soluciones como segmentación de pruebas o entornos optimizados para mitigar las limitaciones de hardware.
