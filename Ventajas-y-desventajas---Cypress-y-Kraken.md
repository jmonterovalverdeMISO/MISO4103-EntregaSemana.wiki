## Tabla comparativa

|Herramienta | Ventajas| Desventajas|
|----|----|---|
|Cypress| - API bastante amigable si se está familiarizado con javascript<br/>-Facilidad para implementar el patrón Page Object por medio del uso de clases | - Problemas de navegación cuando la aplicación accede a más de un dominio <br/> - Manejo de tiempos de espera no está en todos los comandos (por ejemplo visit lo tiene, pero hacer click no) lo que deja en el desarrollador agregar dichos tiempo de forma que no se generen flaky tests|
|Kraken|- Sintaxis para implementación de patrón Given-when-then bastante sencilla de usar<br/> - Ejecución de pruebas bastante rápida en comparación con otras herramientas<br/> - Permite ejecución de pruebas en web y móbiles<br/>- los comandos existentes ya manejan los tiempos de espera entre comandos|- Hereda algunos de los problemas con selectores que tiene selenium (por ejemplo selectores de la forma div:contains("")<br/> - Implementar escenarios muy específicos de validación requiere de alta personalización de los comandos usados|

