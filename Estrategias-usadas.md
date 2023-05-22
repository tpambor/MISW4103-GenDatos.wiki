Las estrategias usadas para la generación de los datos de prueba y escenarios son:

## Datos A-priori

Para esta estrategia se usó la característica de "Scenario Outline" de Gherkin, con Kraken, y se definieron los datos manualmente. Teniendo como base las funcionalidades que se han venido probando en entregas anteriores, se crearon nuevos escenarios para probar las validaciones en diferentes campos de entrada. Por ejemplo, el archivo "tag-name.feature" incluye las validaciones para el campo "Name" de la funcionalidad de crear Tag y se consideran los siguientes escenarios: texto normal, en blanco, texto muy largo, repetido, caracteres especiales y emojis:

![image](https://github.com/tpambor/MISW4103-GenDatos/assets/26026771/b5e915aa-3059-4de5-8566-6e100cbd43d1)

Para otros casos se consideraron, por ejemplo, textos cortos, fechas anteriores o posteriores a la actual, etc.

Estas pruebas pueden encontrarse en la carpeta "Kraken-Apriori" y en total, considerando los diferentes valores en las entradas, se tienen 51 pruebas.
Al ejecutar estas pruebas se encontraron ocho defectos, los cuales fueron reportados en [Issues](https://github.com/tpambor/MISW4103-GenDatos/issues), con números 3, 4, 5, 6, 7, 9, 10, 11 y 12.

## Datos (pseudo) aleatorio dinámico

Para esta estrategia se usó el generador de datos Mockaroo ya que permite generar conjuntos de datos realistas y personalizados según las necesidades del escenario de prueba. Puede generar datos aleatorios que se asemejan a datos reales, lo que ayuda a simular situaciones reales y realizar pruebas más efectivas.
Mockaroo ofrece una amplia gama de tipos de datos, como nombres, direcciones, email, correo electrónico, locación y urls. También permite definir esquemas personalizados con campos específicos y reglas de generación, lo que brinda flexibilidad para adaptar los datos generados a los requisitos de la prueba.
![image](https://github.com/tpambor/MISW4103-GenDatos/assets/1694425/21ff626e-681c-4654-8103-76b84160f904)

La integración de Mockaroo con Cypress es sencilla y se puede lograr mediante la creación de un comando personalizado en Cypress. Esto permite acceder fácilmente a los datos generados en tus pruebas y utilizarlos en tus acciones y aserciones, la unica limitante es la versión de prueba solo permite 1000 por dia.
Para esto se creó un shemas con la definicion de los campos https://mockaroo.com/schemas/ además de crear la api, para poder ser consultada desde cypress. 

![image](https://github.com/tpambor/MISW4103-GenDatos/assets/1694425/e8304c1a-7831-410f-a93b-d325c251051b)

Una de las ventajas es el ahorro de tiempo y esfuerzo, ya que al generar datos automatizados con Mockaroo, se ahorra tiempo en la creación manual de conjuntos de datos de prueba. Esto acelera el proceso de desarrollo de pruebas y facilita la escalabilidad de tus pruebas automatizadas.


## Datos aleatorios

Para esta estrategia se conservaron, en gran medida, los escenarios usados en entregas anteriores, pero se revisaron para que en todos los casos se usaran datos aleatorios generados con la librería Faker.js ( **excepto el login, que se conserva con datos fijos** ). También se cambiaron dos escenarios que eran de navegación, para que ahora fueran de uso de datos. 

Se tienen 21 escenarios en Cypress y 21 escenarios en Kraken. En el caso de Kraken, además de usar la librería Faker.js también se usaron algunas de las opciones propias de esta herramienta para la generación aleatoria de datos. Por ejemplo, en el siguiente escenario se usa una cadena generada aleatoriamente por Kraken y una descripción generada aleatoriamente (internamente, en los step) con Faker.js:

![image](https://github.com/tpambor/MISW4103-GenDatos/assets/26026771/a7f2ffe2-9048-495d-9528-a3f51fdfdaea)

Con estas pruebas se identificaron dos defectos, reportados en [Issues](https://github.com/tpambor/MISW4103-GenDatos/issues), el 1 y el 2.

En el caso de Cypress, se usa la librería Faker.js, por ejemplo, aquí se genera el título y la descripción del post usando varias palabras generadas aleatoriamente:

![image](https://github.com/tpambor/MISW4103-GenDatos/assets/26026771/991bb8c0-6603-4260-8d4a-1708c1d601be)

