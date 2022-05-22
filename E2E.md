## Listado de Escenarios

Los siguientes fueron los escenarios desarrollados con las herramientas playwright y kraken.

| Número | Nombre                                   | Descripción                                                                                                                                                                                                                                                                                             |
| ------ | ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1      | Create member                            | Login<br>Crear miembro<br>Revisar que el miembro fue creado                                                                                                                                                                                                                                             |
| 2      | Create member with same name             | Login<br>Crear miembro con nombre A y email X<br>Revisar que el miembro fue creado<br>Crear miembro con nombre A y email Y<br>Revisar que el miembro fue creado                                                                                                                                         |
| 3      | Create member invalid email              | Login<br>Crear miembro con email invalido<br>Intentar guardar<br>Ver que guardar falla                                                                                                                                                                                                                  |
| 4      | Create member without name               | Login<br>Crear miembro sin nombre<br>Revisar que el miembro fue creado                                                                                                                                                                                                                                  |
| 5      | Create member duplicate email            | Login<br>Crear miembro con email X<br>Validar creación<br>Crear miembro con email Y<br>Validar creación<br>Editar miembro con email Y colocando email de X<br>Intentar guardar<br>Verificar fallo del guardado por duplicado                                                                            |
| 6      | Create member retry                      | Login<br>Crear miembro con email invalido<br>Intentar guardar<br>Confirmar que falló por invalidez<br>Cambiar emaill a email valido<br>Guardar<br>Revisar que el miembro aparece en la lista bien creado                                                                                                |
| 7      | Delete member                            | Login<br>Crear miembro<br>Revisar que el miembro fue creado<br>Entrar a vista de edición de miembro<br>Eliminar miembro<br>Revisar que no aparece y ha sido eliminado correctamente                                                                                                                     |
| 8      | Filter member                            | Login<br>Crear miembro con nombre A<br>Crear miembro con nombre B<br>Filtrar miembro usando parte distintiva del nombre de A<br>Asegurar que aparezca en la lista el miembro A<br>Asegurar que no aparezca en la lista el miembro B                                                                     |
| 9      | Filter member delete                     | Login<br>Crear miembro con nombre A y email B<br>Crear miembro con nombre A y email C<br>Filtrar miembros usando el nombre A<br>Hacer una operación eliminar filtrados<br>Volver a la lista general<br>Filtrar nuevamente con nombre A<br>Validar que ninguno de los miembros con correo B y C aparecen |
| 10     | Filter member remove label               | Login<br>Crear miembro A con label X<br>Crear miembro B con label X<br>Filtrar miembros<br>Hacer una operación múltiple eliminar label X<br>Entrar a vista miembro A y verificar que no tiene label X<br>Entrar a vista miembro B y verificar que no tiene label X                                      |
| 11     | Create post                              | Login<br>Crear Post con título y contenido<br>Publicar Post<br>Validar creación del Post                                                                                                                                                                                                                |
| 12     | Create post without content              | Login<br>Crear Post sin contenido<br>Publicar Post<br>Validar creación del Post                                                                                                                                                                                                                         |
| 13     | Create multiple post with the same title | Login<br>Crear Post con titulo X<br>Publicar Post<br>Validar creación del Post<br>Crear post con titulo X<br>Publicar Post<br>Validar creación del Post                                                                                                                                                 |
| 14     | Create post and edit it                  | Login<br>Crear Post<br>Publicar Post<br>Editar Post<br>Validar Post publicado                                                                                                                                                                                                                           |
| 15     | Create post and delete it                | Login<br>Crear Post<br>Publicar Post<br>Eliminar Post                                                                                                                                                                                                                                                   |


## Análisis y comentarios sobre herramientas

### Playwright

#### Pro

- Su lenguaje robusto, da gran facilidad para escribir las pruebas, permitiendo detallar bastante cada una de ellas.

- Permite realizar DEBUG con puntos de depuración, que adicional, resalta el elemento en el navegador, mostrando visualmente en que parte de la prueba se encuentra.

- Gran ergonomía en su configuración y runner se pueden pasar opciones como `--headed` `--workers` `--repeat-each N` y muchas más que permiten dar una visión general de como están las pruebas y concentrase en una en específico. También se destaca mucho la habilidad de **escoger cual prueba se quiere correr** pasando un flag como `-g 'my test'` para filtrar solo los test que hagan match con el string.
    * La gran ergonomía **es algo invaluable**, pues en pruebas e2e de interfaz flaky es la regla y no la excepción!

- Tiene una amplia documentación, increíblemente descriptiva con todos sus métodos documentados. Que permiten **facilmente** encontrar las funciones necesarias. Acompañado de tutoriales y ejemplos completos y actualizados.

- Excelente reportes y feedback, el output que genera cuando hay fallas es excelente con pantallazos, y bien descrito que punto de la prueba generó la excepción mostrando las lineas incluso con syntax highlighting, esto hace que sea mucho más fácil entender los errores.

- La funcionalidad de sus `Selector` es excelente para encontrar los elementos necesario, un API muy completa y robusta.

- Excelente code-completion/code-intelligence gracias a el correcto uso de TypeScript (tipado completamente) permite saber que es cada cosa en cada contexto de ejecución.

- Permite correr los escenarios en paralelo para rápido feedback localmente.

- La instalación es realmente sencilla sin depender de versiones específicas o versiones anterioes de las herramientas utilizadas para su instalación y ejecución de pruebas, como el entorno de ejecución (NodeJs), la librería para generar datos aleatorios (Faker), etc.

- Posee varios accesorios (fixtures) que ofrecen un entorno de pruebas robusto para las pruebas E2E, adicional se pueden agregar accesorios propios que serán preparados para la ejecución de las pruebas.

- Reportes (screenshots) paso a paso, debugging de alta calidad.

- Todo el dinero de Microsoft para apoyar su desarrollo.

#### Contra

- No hace pruebas en aplicaciones móviles nativa

### Kraken

#### Pro

- Funciona para hacer testing E2E tanto para aplicaciones web, como aplicaciones móviles

- Escritura de test con gherkins, lo que facilita la escritura de pruebas en "lenguaje natural" y **reuso muy sencillo** de lógica (steps) escritos anteriormente.

- Soporte integrado con signaling monkeys y parameters

- Es rápido en la ejecución de tests.

- Buenos reportes.


#### Contra

* Su instalación se hace demasiado compleja y los tutoriales no aportan mucho al proceso.
  * Ejemplo: pide dependencias que no son 100% necesarias, la herramienta no corre si `adb` no está instalado muy a pesar de que solo se corran pruebas **web**.

* Documentación de bajo nivel:
  * Cuando se empieza a hacer una prueba es verdaderamente un panorama oscuro, no se explican las siguientes cosas:
    * Cual es el contexto y a que se tiene acceso dentro de un step de gerkin
      * Que es `this.driver` no se explica que es webdriver.io ni cuales son sus métodos pues queda uno adivinando como y que es cada cosa, se está perdido completamente si no se usa la herramienta.
      * A pesar de que el proyecto está escrito en TypeScript por no hacer buen uso del lenguaje la información útil no se propaga al usuario:
        * Ejemplo: [El browser debería tener su tipo](https://github.com/TheSoftwareDesignLab/Kraken/blob/c62bfe7908b86436e3de2fddc4e3f91c26abdede/src/clients/WebClient.ts#L7) pero se usa `any` por lo cual hay 0 ayuda por parte de el code intelligence.
  * Herramienta poco ergonómica para correr las pruebas:
    * Logging excesivo, se usa por defecto `INFO` y por lo tanto puppeteer lanza miles de lineas mostrando información para nada importante, que no dejan ver donde está el error o los logs que el desarrollador está tratando de lanzar.
      * Fue necesario [implementar una clase interna de Kraken](https://github.com/muniter/e2e_testing_assignment/blob/20c1e453a1ce0fedb8701746656f337705a151b6/src_kraken/support/WebClient.ts#L19) para configurar puppeteer en log level `WARN` y así poder tener unos logs que fuesen útiles.
    * No es configurable que features correr, obligatoriamente corre todos los archivos que terminan en `.feature` que encuentra en la carpeta `/features` esto es muy molesto cuando se está centrando en un test nuevo, o un test flaky toca mover todos los archivos de la carpeta que no se quieran correr y dejar solo el que se quiere. Esto es tan poco ergonómico que fue necesario escribir un [script para automatizar esto](https://github.com/muniter/e2e_testing_assignment/blob/main/helper.lua)

  * Inestabilidad:
    * La herramienta tiene crashes inesperados por problemas internos de su módulo de reporte al hacer parsing de json incompleto sin atrapar excepciones, [bug reportado](https://github.com/TheSoftwareDesignLab/Kraken/issues/1)

### Conclusión

Nos encanta playwright, de kraken solo nos gusta el lenguaje estilo gherkins.

