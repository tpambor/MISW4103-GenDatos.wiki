Las estrategias usadas para la generación de los datos de prueba y escenarios son:

## Datos A-priori

Para esta estrategia se usó la característica de "Scenario Outline" de Gherkin, con Kraken, y se definieron los datos manualmente. Teniendo como base las funcionalidades que se han venido probando en entregas anteriores, se crearon nuevos escenarios para probar las validaciones en diferentes campos de entrada. Por ejemplo, el archivo "tag-name.feature" incluye las validaciones para el campo "Name" de la funcionalidad de crear Tag y se consideran los siguientes escenarios: texto normal, en blanco, texto muy largo, repetido, caracteres especiales:

![image](https://github.com/tpambor/MISW4103-GenDatos/assets/26026771/4150cb07-ff93-4212-a17f-e092867063ba)

Para otros casos se consideraron, por ejemplo, textos cortos, fechas anteriores o posteriores a la actual, etc.

Estas pruebas pueden encontrarse en la carpeta "Kraken-Apriori" y en total, considerando los diferentes valores en las entradas, se tienen 46 pruebas.
Al ejecutar estas pruebas se encontraron siete defectos, los cuales fueron reportados en [Issues](https://github.com/tpambor/MISW4103-GenDatos/issues), con números 3, 4, 5, 6, 7, 9 y 10.

## Datos (pseudo) aleatorio dinámico

Para esta estrategia se usó el generador de datos Mockaroo...

## Datos aleatorios

Para esta estrategia se conservaron, en gran medida, los escenarios usados en entregas anteriores, pero se revisaron para que en todos los casos se usaran datos aleatorios generados con la librería Faker.js ( **excepto el login, que se conserva con datos fijos** ). También se cambiaron dos escenarios que eran de navegación, para que ahora fueran de uso de datos. 

Se tienen 21 escenarios en Cypress y 21 escenarios en Kraken. En el caso de Kraken, además de usar la librería Faker.js también se usaron algunas de las opciones propias de esta herramienta para la generación aleatoria de datos. Por ejemplo, en el siguiente escenario se usa una cadena generada aleatoriamente por Kraken y una descripción generada aleatoriamente (internamente, en los step) con Faker.js:

![image](https://github.com/tpambor/MISW4103-GenDatos/assets/26026771/a7f2ffe2-9048-495d-9528-a3f51fdfdaea)

Con estas pruebas se identificaron dos defectos, reportados en [Issues](https://github.com/tpambor/MISW4103-GenDatos/issues), el 1 y el 2.
