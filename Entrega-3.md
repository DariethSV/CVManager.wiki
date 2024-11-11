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

| **Nombre del patrón**                           |                       Observer                          |
|-------------------------------------------------|-------------------------------------------------|
| **Clasificación del patrón** (creación, estructura, comportamiento) |                  Comportamiento                            |
| **Intención** (¿Qué problema pretende resolver el patrón?) |                    Permitir que los cambios en el DOM (como la aparición de formularios en las páginas de empleo) sean detectados automáticamente por la extensión sin la necesidad de sondear continuamente el estado del DOM. Esto permite que el proyecto reaccione a cambios en tiempo real, activando el autocompletado cuando detecta un formulario.                             |
| **Aplicabilidad** (Usos comunes y criterios de aplicabilidad del patrón) |              El patrón Observer es útil cuando:
1.La extensión necesita detectar automáticamente la aparición de formularios en la página sin una verificación constante y manual de cambios.
2.Es necesario que el sistema esté al tanto de los cambios en tiempo real en las páginas web para activar el autocompletado cuando se cumplan ciertas condiciones.                                   |
| **Estructura** (Diagramas de clases oportunos para describir las clases que intervienen en el patrón) |                                                 |
| **Participantes** (Enumeración y descripción de las entidades abstractas que participan en el patrón) |         1.Subject (DOM de la página): Fuente de cambios que necesita ser monitoreada.
2.Observer (MutationObserver): Monitorea el DOM en busca de cambios (como la aparición de un formulario) y ejecuta la función de detección de formulario cuando ocurre un cambio relevante.                                    |
| **Colaboraciones** (Explicación de las interrelaciones que se dan entre los participantes) |              El MutationObserver actúa como observador de los cambios en el DOM de la página. Cuando detecta la presencia de un formulario, se activa detect_form() en content.js, lo cual permite que la extensión inicie el proceso de autocompletado si el formulario es detectado correctamente.                          |
| **Consecuencias** (Consecuencias positivas y negativas en el diseño derivadas de la aplicación del patrón) |       Positivas:
-Facilita la detección automática de formularios sin necesidad de hacer sondeo constante.
-Mantiene el código desacoplado, ya que MutationObserver solo escucha cambios en el DOM sin tener dependencia directa en el contenido específico de la página.
Negativas:
-Puede impactar el rendimiento si se observa una gran cantidad de nodos o si la estructura de la página cambia con mucha frecuencia.                  |
| **Implementación** (Técnicas o comentarios oportunos de cara a la implementación del patrón) |                                                 |
| **Código de ejemplo** (Enlace del repositorio en el cual se encuentra el código que implementa el patrón. Si el patrón no se aplicó al proyecto, describa cómo lo implementaría en su proyecto: por qué, en qué parte del código, cómo ...) |       https://github.com/DariethSV/CVManager
Código implementado en content.js con MutationObserver.                                          |
| **Usos conocidos** (Ejemplos de sistemas reales que usan el patrón) |        -Redes sociales y sistemas de noticias que actualizan automáticamente el contenido cuando hay nuevos posts.
-Páginas de e-commerce que reaccionan a cambios en los filtros o en los resultados de búsqueda en tiempo real.
-Aplicaciones web que monitorean cambios en el DOM para activar funciones contextuales (como autocompletado o sugerencias).                                         |
| **Patrones relacionados** (Referencias cruzadas con otros patrones) |     -Mediator: Puede usarse junto con Observer para coordinar la comunicación entre varios módulos que escuchan eventos en el DOM.
-Singleton: Si la instancia de MutationObserver es única en la extensión, puede combinarse con Singleton para asegurar que solo se crea un observador de DOM por página.                                            |




# 7. Conclusiones y lecciones aprendidas.




# 8. Referencias