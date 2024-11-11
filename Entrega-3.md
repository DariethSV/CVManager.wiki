# 1. Aspectos generales

## Introducción


# 2. Evaluación Sprint anterior


# 3. Planificación Sprint actual

# 4. Aspectos estructurales y arquitectónicos 

## 4.1. Arquitectura propuesta


## 4.2. Vista lógica - Diagrama de clases de implementación



## 4.3. Vista física - Diagrama de despliegue

## 4.4. Persistencia


# 5. Principios y patrones de diseño

## 5.1. Principios SOLID


## 5.2. Patrones GRASP


## 5.3. Clean Code


# 6. Funcionalidad y demostración

## 6.1. Patrones de diseño
PATRÓN OBSERVER

| **Nombre del patrón**                           |                       Observer                          |
|-------------------------------------------------|-------------------------------------------------|
| **Clasificación del patrón** (creación, estructura, comportamiento) |                  Comportamiento                            |
| **Intención** (¿Qué problema pretende resolver el patrón?) |                    Permitir que los cambios en el DOM (como la aparición de formularios en las páginas de empleo) sean detectados automáticamente por la extensión sin la necesidad de sondear continuamente el estado del DOM. Esto permite que el proyecto reaccione a cambios en tiempo real, activando el autocompletado cuando detecta un formulario.                             |
| **Aplicabilidad** (Usos comunes y criterios de aplicabilidad del patrón) |              El patrón Observer es útil cuando: 1) La extensión necesita detectar automáticamente la aparición de formularios en la página sin una verificación constante y manual de cambios. 2) Es necesario que el sistema esté al tanto de los cambios en tiempo real en las páginas web para activar el autocompletado cuando se cumplan ciertas condiciones.                                   |
| **Estructura** (Diagramas de clases oportunos para describir las clases que intervienen en el patrón) |            MutationObserver actúa como el Observer, mientras que el DOM (documento HTML) de la página actúa como el Subject. Cuando el DOM cambia, el Observer reacciona automáticamente.                                     |
| **Participantes** (Enumeración y descripción de las entidades abstractas que participan en el patrón) |         1.Subject (DOM de la página): Fuente de cambios que necesita ser monitoreada. 2.Observer (MutationObserver): Monitorea el DOM en busca de cambios (como la aparición de un formulario) y ejecuta la función de detección de formulario cuando ocurre un cambio relevante.            |
| **Colaboraciones** (Explicación de las interrelaciones que se dan entre los participantes) |              El MutationObserver actúa como observador de los cambios en el DOM de la página. Cuando detecta la presencia de un formulario, se activa detect_form() en content.js, lo cual permite que la extensión inicie el proceso de autocompletado si el formulario es detectado correctamente.                          |
| **Consecuencias** (Consecuencias positivas y negativas en el diseño derivadas de la aplicación del patrón) |       **Positivas:** 1) Facilita la detección automática de formularios sin necesidad de hacer sondeo constante. 2) Mantiene el código desacoplado, ya que MutationObserver solo escucha cambios en el DOM sin tener dependencia directa en el contenido específico de la página. **Negativas:** 1)Puede impactar el rendimiento si se observa una gran cantidad de nodos o si la estructura de la página cambia con mucha frecuencia.                  |
| **Implementación** (Técnicas o comentarios oportunos de cara a la implementación del patrón) |                      MutationObserver implementa el patrón Observer para detectar formularios en el DOM y activar el autocompletado. Por ejemplo: ```javascript <br> const observer = new MutationObserver((mutations) => { <br> mutations.forEach((mutation) => { <br> if (detect_form()) { observer.disconnect(); } }); }); <br> observer.observe(document.body, { childList: true, subtree: true }); <br>``` Este código observa el body de la página y activa detect_form() cuando un formulario es detectado, permitiendo que la extensión inicie el proceso de autocompletado.                           |
| **Código de ejemplo** (Enlace del repositorio en el cual se encuentra el código que implementa el patrón. Si el patrón no se aplicó al proyecto, describa cómo lo implementaría en su proyecto: por qué, en qué parte del código, cómo ...) |       https://github.com/DariethSV/CVManager   (Código implementado en content.js con MutationObserver.)                                          |
| **Usos conocidos** (Ejemplos de sistemas reales que usan el patrón) |        Redes sociales y sistemas de noticias que actualizan automáticamente el contenido cuando hay nuevos posts; páginas de e-commerce que reaccionan a cambios en los filtros o en los resultados de búsqueda en tiempo real y aplicaciones web que monitorean cambios en el DOM para activar funciones contextuales (como autocompletado o sugerencias).                                         |
| **Patrones relacionados** (Referencias cruzadas con otros patrones) |     Mediator que puede usarse junto con Observer para coordinar la comunicación entre varios módulos que escuchan eventos en el DOM y Singleton cuando la instancia de MutationObserver es única en la extensión, puede combinarse con Singleton para asegurar que solo se crea un observador de DOM por página.                                            |




PATRÓN FACADE

| **Nombre del patrón**                           |                       Facade                          |
|-------------------------------------------------|-------------------------------------------------|
| **Clasificación del patrón** (creación, estructura, comportamiento) |                  Estructura      |
| **Intención** (¿Qué problema pretende resolver el patrón?) |                    Simplificar la interacción entre diferentes módulos de la extensión y el backend. El patrón Facade permite que el código de la extensión (content.js y popup.js) interactúe con el almacenamiento (chrome.storage) y el backend sin preocuparse por los detalles de implementación, facilitando así la gestión de estado.                           |
| **Aplicabilidad** (Usos comunes y criterios de aplicabilidad del patrón) |                       En este proyecto, Facade es útil cuando: 1) Necesitas centralizar y simplificar las interacciones con chrome.storage para almacenar el estado de detección de formularios o datos del usuario. 2) El frontend de la extensión requiere acceder o actualizar datos en el backend sin un acoplamiento directo a los detalles de almacenamiento.                       |
| **Estructura** (Diagramas de clases oportunos para describir las clases que intervienen en el patrón) |                  chrome.storage actúa como la Facade que simplifica la interacción con el almacenamiento, mientras que el frontend (content.js/popup.js) actúa como cliente de la Facade.                               |
| **Participantes** (Enumeración y descripción de las entidades abstractas que participan en el patrón) |        1) Facade (chrome.storage API): Centraliza el manejo del almacenamiento para los datos de usuario, el estado de formularios y la configuración de la extensión. 2) Clientes (content.js y popup.js): Utilizan la API de la Facade para realizar operaciones de almacenamiento sin preocuparse por los detalles.       |
| **Colaboraciones** (Explicación de las interrelaciones que se dan entre los participantes) |              El chrome.storage actúa como una Facade entre los scripts de la extensión y el backend, simplificando el almacenamiento y recuperación de datos en el almacenamiento local de Chrome. Esto permite que popup.js y content.js manejen el estado sin gestionar directamente los detalles de almacenamiento.                          |
| **Consecuencias** (Consecuencias positivas y negativas en el diseño derivadas de la aplicación del patrón) |          **Positivas:** 1) Simplifica el código de la extensión y facilita el mantenimiento al reducir la dependencia de chrome.storage. 2) Si cambia la implementación del almacenamiento, los clientes no necesitan modificaciones. **Negativas:** 1) Puede hacer el sistema más complejo si se centralizan demasiadas operaciones en la Facade.               |
| **Implementación** (Técnicas o comentarios oportunos de cara a la implementación del patrón) |                     chrome.storage se utiliza como una Facade para almacenar y recuperar información (estado de formularios, información del usuario). Por ejemplo: ```javascript<br>chrome.storage.local.set({ form_detected: true });<br>chrome.storage.local.get('form_detected', (result) => { console.log(result.form_detected); });<br>```                         |
| **Código de ejemplo** (Enlace del repositorio en el cual se encuentra el código que implementa el patrón. Si el patrón no se aplicó al proyecto, describa cómo lo implementaría en su proyecto: por qué, en qué parte del código, cómo ...) |    https://github.com/DariethSV/CVManager   (El código actual en popup.js y content.js usa chrome.storage para centralizar el almacenamiento de datos.)           |
| **Usos conocidos** (Ejemplos de sistemas reales que usan el patrón) |         Aplicaciones y extensiones que gestionan datos de usuario o estado en el almacenamiento local.                                       |
| **Patrones relacionados** (Referencias cruzadas con otros patrones) |            Adapter que facilita la adaptación de interfaces en combinación con Facade.                               |


PATRÓN STRATEGY

| **Nombre del patrón**                           |                       Strtegy                          |
|-------------------------------------------------|-------------------------------------------------|
| **Clasificación del patrón** (creación, estructura, comportamiento) |                  Comportamiento       |
| **Intención** (¿Qué problema pretende resolver el patrón?) |                    Permitir que el proceso de autocompletado de formularios se adapte dinámicamente a diferentes plataformas (Magneto, LinkedIn, etc.) dependiendo de las variaciones en los campos y la estructura de cada formulario.                           |
| **Aplicabilidad** (Usos comunes y criterios de aplicabilidad del patrón) |                       Strategy es útil cuando: existen múltiples plataformas de empleo con campos distintos en sus formularios, y se necesita adaptar la lógica de autocompletado según la plataforma detectada y cuando quieres evitar usar condicionales extensos que manejen variaciones de plataformas en el mismo código.                       |
| **Estructura** (Diagramas de clases oportunos para describir las clases que intervienen en el patrón) |               Strategy se implementa como diferentes estrategias de llenado de formularios para cada plataforma, mientras que un Context selecciona la estrategia apropiada en tiempo de ejecución.                 |
| **Participantes** (Enumeración y descripción de las entidades abstractas que participan en el patrón) |        1) Contexto: Selecciona y ejecuta la estrategia de llenado de formulario apropiada. 2) Estrategias concretas: Implementan el llenado específico para cada plataforma (Magneto, LinkedIn, etc.).       |
| **Colaboraciones** (Explicación de las interrelaciones que se dan entre los participantes) |              content.js selecciona y aplica una estrategia basada en la página detectada, lo que permite cambiar dinámicamente la lógica de autocompletado según la estructura del formulario de cada plataforma.                          |
| **Consecuencias** (Consecuencias positivas y negativas en el diseño derivadas de la aplicación del patrón) |          **Positivas:** 1) Permite cambiar la lógica de autocompletado sin modificar el código principal. 2) Simplifica el mantenimiento y la escalabilidad cuando se soportan nuevas plataformas. **Negativas:** 1) Puede requerir más código para definir una estrategia por cada plataforma soportada.               |
| **Implementación** (Técnicas o comentarios oportunos de cara a la implementación del patrón) |                   Para cada plataforma, define una estrategia de autocompletado y selecciona la estrategia apropiada en tiempo de ejecución: ```javascript<br>function autoComplete(strategy) { strategy.fillForm(); }<br>const magnetoStrategy = { fillForm: () => { /* Llenado específico para Magneto */ } };<br>const linkedInStrategy = { fillForm: () => { /* Llenado específico para LinkedIn */ } };<br>autoComplete(magnetoStrategy);<br>```                              |
| **Código de ejemplo** (Enlace del repositorio en el cual se encuentra el código que implementa el patrón. Si el patrón no se aplicó al proyecto, describa cómo lo implementaría en su proyecto: por qué, en qué parte del código, cómo ...) |    https://github.com/DariethSV/CVManager   (Este patrón se podría implementar en la lógica de autocompletado en content.js, seleccionando la estrategia según la plataforma.)           |
| **Usos conocidos** (Ejemplos de sistemas reales que usan el patrón) |         Formularios dinámicos y motores de recomendación en plataformas de empleo y comercio electrónico.                            |
| **Patrones relacionados** (Referencias cruzadas con otros patrones) |            Factory Method que podría usarse para instanciar las estrategias de autocompletado.                               |

                                                                                                                                                                                                                                                                        


PATRÓN COMMAND

| **Nombre del patrón**                           |                       Command                          |
|-------------------------------------------------|-------------------------------------------------|
| **Clasificación del patrón** (creación, estructura, comportamiento) |                  Comportamiento       |
| **Intención** (¿Qué problema pretende resolver el patrón?) |                    Estandarizar la ejecución de acciones en la extensión, como abrir el popup o procesar datos del formulario, encapsulando cada solicitud como un comando separado. Esto permite modularizar las acciones y reducir el acoplamiento.                           |
| **Aplicabilidad** (Usos comunes y criterios de aplicabilidad del patrón) |                       Command es útil cuando: 1) La extensión requiere acciones diversas (como autocompletar, abrir el popup, etc.) y necesitas que cada acción sea manejada de manera modular. 2) Las acciones necesitan ser ejecutadas bajo demanda desde distintos módulos (popup.js y content.js).                      |
| **Estructura** (Diagramas de clases oportunos para describir las clases que intervienen en el patrón) |             Los comandos (open_popup, FORM_DATA, etc.) son manejados en popup.js y content.js, permitiendo ejecutar cada acción de manera independiente.                   |
| **Participantes** (Enumeración y descripción de las entidades abstractas que participan en el patrón) |          1) Invoker (chrome.runtime): Envía los mensajes que actúan como comandos para activar diferentes funciones en la extensión. 2) ConcreteCommands (acciones específicas): Implementan acciones como open_popup o FORM_DATA en función de los mensajes recibidos.               |
| **Colaboraciones** (Explicación de las interrelaciones que se dan entre los participantes) |              chrome.runtime.onMessage actúa como Invoker para enviar y recibir mensajes, que activan los comandos en popup.js o content.js. Cada comando ejecuta la acción necesaria de acuerdo con el mensaje recibido.                          |
| **Consecuencias** (Consecuencias positivas y negativas en el diseño derivadas de la aplicación del patrón) |          **Positivas:** 1) Permite manejar acciones de manera flexible y modular. 2) Facilita la adición de nuevos comandos sin modificar el código principal.**Negativas:** 1) Podría incrementar la complejidad si se definen muchos comandos pequeños.               |
| **Implementación** (Técnicas o comentarios oportunos de cara a la implementación del patrón) |                  Command se implementa con mensajes chrome.runtime.sendMessage, que activan comandos específicos en popup.js o content.js: ```javascript<br>chrome.runtime.sendMessage({ action: 'open_popup' });<br>chrome.runtime.sendMessage({ type: 'FORM_DATA', data: { /* datos */ } });<br>```                               |
| **Código de ejemplo** (Enlace del repositorio en el cual se encuentra el código que implementa el patrón. Si el patrón no se aplicó al proyecto, describa cómo lo implementaría en su proyecto: por qué, en qué parte del código, cómo ...) |    https://github.com/DariethSV/CVManager   (Este patrón está presente en el uso de chrome.runtime.sendMessage para activar acciones en el popup.)           |
| **Usos conocidos** (Ejemplos de sistemas reales que usan el patrón) |         Manejo de acciones en interfaces de usuario dinámicas.                            |
| **Patrones relacionados** (Referencias cruzadas con otros patrones) |            Chain of Responsibility que podría extender Command para pasar comandos entre distintos receptores.                            |





# 7. Conclusiones y lecciones aprendidas.




# 8. Referencias