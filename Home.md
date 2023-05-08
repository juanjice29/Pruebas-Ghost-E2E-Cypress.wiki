# Pruebas E2E con cypress para la aplicación bajo pruebas Ghost 3.41.1

### Ventajas
1. Cypress cuenta con una amplia documentación y una comunidad solida para , esto nos permitió desarrollar las pruebas mas rápido, y también encontrar mas fácilmente la solución de algunos errores que se nos presentaron al momento de desarrollar los escenarios. También cuenta con la sinergia de muchas librerías.
2. Es posible ejecutar múltiples escenarios en un mismo archivo spec.js, esto es muy útil por que podemos hacer la reutilización de código, adicionalmente podemos definir funciones globales en el directorio de support, esto ahorra mucho esfuerzo al momento de implementar escenarios que utilizan otros escenarios, como el claro ejemplo de loggearse en cada escenario. De esta misma forma estamos cumplido con el patrón page objet model.
3. Instalación de librerías para generar reportes mas sofisticados y/o elaborados, en nuestro caso utilizamos mochawesome, para generar un reporte mas especifico que nos muestra por cada funcionalidad una pagina web con todos los escenarios, todo esto sin mencionar que, por si solo cypress ofrece gran variedad de herramientas para hacer capturas y recordings.


### Desventajas