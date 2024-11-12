# 1. Aspectos generales

## Introducción

Problema
La búsqueda de empleo requiere a menudo que los candidatos completen formularios similares en cada plataforma de empleo, como LinkedIn, Computrabajo o Magneto. Esta repetición es tediosa y puede conducir a perfiles incompletos o inconsistentes, lo cual impacta negativamente las oportunidades de los candidatos para atraer la atención de los reclutadores. Además, la creación de perfiles detallados y actualizados en todas las plataformas puede requerir mucho tiempo, lo que dificulta el proceso de búsqueda de empleo, especialmente para aquellos que necesitan postularse en múltiples sitios.

Solución
Nuestra solución propone una extensión de navegador que permite a los usuarios cargar y gestionar su hoja de vida en un único lugar. La extensión cuenta con funcionalidades clave que agilizan y automatizan el proceso de postulación en múltiples plataformas:

1. Carga y almacenamiento centralizado de la hoja de vida: Los usuarios pueden cargar su CV una sola vez en la extensión. A partir de aquí, el sistema procesa y guarda esta información en un formato estandarizado y optimizado, para que esté lista para ser utilizada en cualquier formulario de empleo.

2. Autocompletado de formularios en plataformas externas: La extensión detecta automáticamente formularios en diversas plataformas de empleo y utiliza el perfil guardado del usuario para rellenar los campos de manera precisa. Esto no solo facilita el proceso de registro, sino que también ayuda a evitar inconsistencias y errores en los datos. 

    - Tecnología detrás del autocompletado: Utilizamos la API de Groq para hacer coincidir las etiquetas de los campos de formularios externos con los datos relevantes del CV del usuario, asegurando que la información se ajuste correctamente en cada plataforma.
  
3. Seguimiento de aplicaciones y mejoras al perfil: Cada vez que el usuario utiliza la función de autocompletar, la extensión guarda un registro de la página en la que se ha utilizado. Esta funcionalidad es esencial para que el usuario pueda hacer un seguimiento de sus postulaciones y evaluar dónde ha tenido éxito. La extensión también permite editar y mejorar el CV en función de recomendaciones de la API de Groq, que ayuda a optimizar el perfil con términos clave y sinónimos relevantes.

4. Personalización y edición en tiempo real: La herramienta no solo autocompleta, sino que permite al usuario ajustar información específica para cada plataforma. Esto ayuda a que cada perfil esté personalizado según el contexto de cada postulación, maximizando el atractivo de los perfiles.

Beneficios
- Ahorro de tiempo y eficiencia: Al eliminar la repetición de datos en múltiples formularios, los candidatos pueden enfocarse en encontrar y seleccionar mejores oportunidades de trabajo.
- Reducción de errores y mayor consistencia: La información del candidato se completa de manera consistente en cada formulario, lo cual reduce errores y asegura que cada perfil refleje con precisión sus habilidades y experiencia.
- Mejora de la visibilidad del candidato: Con perfiles más completos y optimizados, el candidato puede captar mejor la atención de los reclutadores, lo que maximiza sus oportunidades laborales.

Implementación técnica
La extensión utiliza tecnologías como Django para el backend y la API de Groq para el procesamiento de texto en lenguaje natural. Django permite gestionar el almacenamiento y la actualización de los datos del usuario, mientras que Groq asegura que los términos del CV coincidan adecuadamente con los campos de diversas plataformas, independientemente de las diferencias en la estructura de los formularios.

Con esta solución, estamos resolviendo la problemática de la repetición de datos, optimizando el tiempo de los candidatos y haciendo que el proceso de búsqueda de empleo sea más eficiente y efectivo.



# 2. Evaluación Sprint anterior
-![image](https://github.com/user-attachments/assets/f747e5d4-67a4-4328-9b30-a947743aa843)

-![image](https://github.com/user-attachments/assets/85e4d09f-005c-4c77-ae46-9e196057deaf)

-![image](https://github.com/user-attachments/assets/1d1f1848-9c74-43bd-87f1-df1b1bf92e66)


Retrospectiva del Sprint: La retrospectiva del sprint pasado se llevó a cabo utilizando la técnica "Start, Stop, Continue". Esta técnica permitió al equipo identificar claramente los aspectos que deben comenzar, detenerse o continuar en el proceso de desarrollo de la extensión "CVManager" para mejorar la eficiencia y calidad en la siguiente iteración.
Observaciones Principales de la Retrospectiva:
•	Start (Comenzar):
o	Integrar pruebas automatizadas para evitar errores en la fase de producción, especialmente en el autocompletado y en la sincronización de datos.
o	Mejorar la comunicación en tiempo real entre el equipo durante el desarrollo, usando herramientas de colaboración como Slack o Microsoft Teams para resolver problemas rápidamente.
•	Stop (Detener):
o	Evitar implementar nuevas funcionalidades sin una validación inicial de los requisitos para prevenir retrabajos.
o	Reducir la dependencia de ambientes externos para las pruebas de autocompletado en plataformas de terceros, dado que estos pueden generar problemas de permisos y accesibilidad.
•	Continue (Continuar):
o	Mantener las ceremonias diarias de seguimiento, como los dailys y weeklys, para asegurar que el equipo esté alineado y al tanto de los progresos y obstáculos.
o	Seguir documentando cada avance en el repositorio para asegurar trazabilidad y facilitar la consulta de versiones anteriores.
Acciones de Mejora para el Próximo Sprint:
1.	Implementar una fase de revisión de requisitos para asegurar que todas las nuevas funcionalidades sean alineadas con las necesidades del usuario.
2.	Configurar un entorno de pruebas que emule las condiciones de las plataformas externas (LinkedIn, Computrabajo, etc.), para minimizar problemas de permisos y accesibilidad en entornos externos.
3.	Automatizar las pruebas de autocompletado para verificar que la funcionalidad sea consistente y cumpla con el criterio de calidad sin errores en diferentes tipos de formularios.
4.	Incluir validaciones de datos en la carga de la hoja de vida para garantizar integridad y consistencia en los datos almacenados y evitar duplicaciones.
Evaluación de Requerimientos Funcionales y No Funcionales Completados:
1.	Funcionalidades implementadas:
o	FR-04: Cargar hoja de vida
o	FR-05: Notificar sobre información faltante en la hoja de vida
o	FR-11: Notificar sobre campos no llenados
o	FR-13: Subir más de una hoja de vida
o	FR-14: Eliminar hoja de vida
o	FR-15: Almacenamiento de versiones de hojas de vida
o	FR-07: Vista de administrador
o	FR-12: Opción de crear o cargar hoja de vida
o	FR-06: Inicio y registro de usuarios
o	NF-02: Tener una interfaz intuitiva
o	NF-03: Asegurar la integridad de los datos evitando su duplicación
o	FR-01: Autocompletado con hoja de vida
o	NF-04: Autocompletar al menos el 90% de la información del formulario
2.	Ceremonias de Daily y Weekly:
o	Las reuniones diarias (dailys) y semanales (weeklys) fueron realizadas de acuerdo con el plan de trabajo, donde se identificaron y solucionaron los bloqueos en la funcionalidad de autocompletado y en la gestión de permisos para acceder a plataformas externas.
Conclusión: En este sprint, el equipo logró completar la mayor parte de las funcionalidades y requerimientos planeados, y se han documentado los avances en el repositorio del proyecto. Se han implementado funcionalidades clave como el autocompletado de información en formularios de empleo externos, la carga y gestión de múltiples versiones de hojas de vida, y una interfaz intuitiva para los usuarios.
Para el siguiente sprint, se priorizará la estabilidad de las funcionalidades en entornos de producción y se mejorarán las pruebas automatizadas para asegurar la robustez del sistema en plataformas de terceros.



# 3. Planificación Sprint actual

Historias de Usuario Priorizadas para el Sprint Actual
Para este sprint, hemos priorizado las siguientes Historias de Usuario, centradas en mejorar la funcionalidad de autocompletado y la gestión de la hoja de vida dentro de nuestra extensión de navegador, desarrollada para facilitar la postulación en plataformas de empleo.
Historias Priorizadas:
Áreas Principales:
1.	Área de Visualización y Descarga de Hoja de Vida
o	FR-17: Visualización de hoja de vida - Permite a los usuarios visualizar su hoja de vida en el sistema, facilitando la revisión antes de postular.
o	FR-09: Descargar hoja de vida - Agrega la opción de descargar la hoja de vida en diferentes formatos.
2.	Área de Modificación y Optimización
o	FR-02: Modificar hoja de vida - Los usuarios pueden editar y actualizar la información de su hoja de vida para asegurarse de que está actualizada para cada postulación.
o	NF-01: Tener un tiempo óptimo de respuesta - Optimiza la velocidad de carga y respuesta de la aplicación, mejorando la experiencia del usuario.
3.	Área de Gestión de Versiones y Administración
o	FR-15: Almacenamiento de versiones de hojas de vida - Permite guardar y gestionar diferentes versiones de la hoja de vida, adaptándose a diferentes tipos de postulaciones.
o	FR-07: Vista de administrador - Proporciona una vista especial para los administradores, permitiendo una mejor gestión y supervisión de los usuarios y sus hojas de vida.
Reflejo en el Backlog de GitHub
El backlog en GitHub ha sido actualizado con las Historias de Usuario priorizadas para este sprint, reflejando el progreso en cada una de las áreas (Visualización, Modificación/Optimización, y Gestión de Versiones/Administración). Las tareas se han distribuido entre el equipo según las estimaciones y los roles de cada miembro, y se pueden observar en las secciones To Do, In Progress y Done.
Evidencia del Backlog en GitHub: 
- ![image](https://github.com/user-attachments/assets/3153873d-c5e3-46c5-b820-55a9fa0b9d7e)

- ![image](https://github.com/user-attachments/assets/ba5e75fa-77b8-4ce7-8745-6ff5b52315d7)

- ![image](https://github.com/user-attachments/assets/06a36fbe-22be-4dc2-9354-8d23e851e87c)


Link al Sprint Backlog en GitHub: https://github.com/users/DariethSV/projects/1/views/1


# 4. Aspectos estructurales y arquitectónicos 

## 4.1. Arquitectura propuesta

<img width="513" alt="{9B7A6529-DE12-42F8-9CA0-CC241BD6681F}" src="https://github.com/user-attachments/assets/bc88f8c2-99e9-4b69-89b1-6ef822089dbb">
<img width="374" alt="{70A1852B-ED89-4708-A1CC-4473390B505F}" src="https://github.com/user-attachments/assets/40b278c1-b309-4b38-9ecc-d19962c8a53c">
<img width="467" alt="{3168DFCA-D903-48B4-B213-F753D9D7C29F}" src="https://github.com/user-attachments/assets/c8c027f3-8b69-4969-824a-748f607fc6a4">


## 4.2. Vista lógica - Diagrama de clases de implementación

![Class_diagram](https://github.com/user-attachments/assets/5d9057cf-7c85-47cf-8153-68facbe09ebb)


## 4.3. Vista física - Diagrama de despliegue

![Deployment_diagram (1)](https://github.com/user-attachments/assets/549c9c60-85e3-436a-9403-9fc777160ee7)

## 4.4. Persistencia

**Motor de Persistencia Utilizado:**  
SQLite

**Modelo de Persistencia:**  
El sistema utiliza una base de datos SQL (SQLite) para almacenar información persistente relacionada con los usuarios, hojas de vida, configuraciones, y el historial de autocompletado. La base de datos almacena los siguientes modelos:

- **Customer:** Almacena la información básica del usuario, incluyendo los campos `resume_used` y `resume_uploaded_used`, que indican la hoja de vida seleccionada por el usuario.
- **Resume:** Almacena las hojas de vida creadas dentro de la aplicación, permitiendo su uso para el autocompletado de formularios en distintas plataformas de empleo.
- **Resume_Uploaded:** Almacena las hojas de vida que el usuario ha subido en formato PDF. Este modelo incluye tanto el path del archivo como el contenido extraído, facilitando el procesamiento y asociación de los datos en los formularios.

**Justificación del Uso de SQLite:**  

- **Ligereza y Simplicidad:** SQLite es un motor de base de datos ligero y fácil de configurar, ideal para aplicaciones de tamaño medio o para entornos de desarrollo rápido como una extensión de navegador.
- **Integración con Django:** Django viene configurado por defecto para trabajar con SQLite, lo que facilita su uso sin requerir configuraciones adicionales. Esto permite a los desarrolladores centrarse en el desarrollo de funcionalidades en lugar de en la administración de bases de datos complejas.
- **Persistencia Local para Pruebas y Desarrollo:** Dado que el proyecto se centra en el manejo de información de usuario (hojas de vida, datos de autocompletado, historial de uso), SQLite es suficiente para almacenar y consultar estos datos de manera eficiente sin necesidad de un sistema de base de datos más complejo.
  
SQLite proporciona una solución adecuada y escalable para este proyecto, ofreciendo persistencia de datos con una configuración mínima, lo que resulta en una gestión de datos efectiva y adecuada para las necesidades actuales del proyecto.

# 5. Principios y patrones de diseño

## 5.1. Principios SOLID
**Single Responsibility Principle**
* Cada función en el archivo popup.js tiene una única responsabilidad, como redirect_to_customer_view() para mostrar la vista de cliente, log_out() para gestionar el cierre de sesión y check_customer_resume() para verificar si el cliente tiene una hoja de vida. Por ejemplo: Esta función se encarga únicamente del cierre de sesión, eliminando la información del usuario y refrescando la página. No realiza ninguna otra tarea, cumpliendo así el SRP.    
![image](https://github.com/user-attachments/assets/7bd8cecd-d49a-4f5a-aa72-f11eb9a60fff)

* También podemos presencia este principio en las views de Django, como por ejemplo en la app Access la view encargada de registrar usuarios llamada register_user se encarga exclusivamente de manejar el registro de un usuario, desde las validaciones hasta la creación del usuario, y no incluye ninguna otra lógica que no esté relacionada con el registro.

![image](https://github.com/user-attachments/assets/d64be5a0-b663-4d92-8ef5-45cf02f31c33)


**Open/Closed Principle**
* La estructura del listener de mensajes en content.js permite que se añadan nuevas acciones en el futuro sin modificar el bloque existente, gracias al uso de un if con diferentes tipos de mensajes.    
![image](https://github.com/user-attachments/assets/80e9d7d5-6e53-4572-ac5b-1c3287fb6a1b)
Esto cumple con el OCP porque, si se necesita implementar una nueva acción, solo se debe agregar un nuevo caso else if, sin alterar la estructura existente.    

* En django la estructura de match_inputs_info_resume y match_inputs_info_resume_uploaded permite manejar diferentes fuentes de currículums sin cambiar la lógica principal del emparejamiento.

**Liskov Substitution Principle**
* en este caso, el código de la extensión no muestra clases o herencia que puedan aplicar directamente este principio, ya que el código está estructurado en funciones y módulos. Sin embargo, el código sigue la idea básica de que cada función es intercambiable dentro de su propósito, como las funciones redirect_to_customer_view() y redirect_to_admin_view() en popup.js, que son intercambiables en función del tipo de usuario.    
* En Django aunque no se utiliza herencia directa en este código, la separación entre Customer y Admin_Custom_User en el modelo permite que funciones como authenticate y login puedan trabajar con ambos tipos de usuario de forma intercambiable. Esto se observa en la función login_user:    
![image](https://github.com/user-attachments/assets/05f74421-545f-4331-b79b-64052d0d7ef9)


**Interface Segregation Principle**
* redirect_to_customer_view() y redirect_to_admin_view() muestran vistas diferentes basadas en el tipo de usuario sin mezclar funcionalidad. Estas funciones solo contienen la lógica para manejar las vistas específicas, en lugar de un enfoque general que mezcle vistas de cliente y administrador.
![image](https://github.com/user-attachments/assets/6df9081a-44b0-4464-842e-1f7ddeeb2866)
* En Django La función register_user verifica si el usuario es un cliente o administrador y maneja cada caso por separado. Esto evita que ambos tipos de usuarios dependan de funcionalidades que no les son relevantes, como se ve en register_user y login_user. Al tener funciones separadas para subir, emparejar, y guardar currículums (upload_resume, match_inputs_info_resume, etc.), se evita que las vistas dependan de funcionalidades no requeridas para la lógica de cada tarea.    

**Dependency Inversion Principle**
chrome.runtime.sendMessage se utiliza en detect_form() para enviar un mensaje sin depender de una implementación específica del receptor. Esto significa que, independientemente de qué componente reciba el mensaje, la funcionalidad se mantiene.
![image](https://github.com/user-attachments/assets/85835101-d4a6-4828-8cca-a64623947f65)
Esto permite cambiar la lógica de procesamiento de mensajes en el receptor sin modificar la forma en que detect_form() envía los datos, cumpliendo con el DIP.    

*En Django El código en la función extract_content_pdf depende de pdfplumber para extraer el contenido de archivos PDF. Sin embargo, el diseño de la función hace posible reemplazar pdfplumber por otra librería en el futuro, simplemente modificando esta función sin cambiar el código que depende de ella.

## 5.2. Patrones GRASP    
**Bajo Acoplamiento**    
* Extensión: En el archivo content.js, el uso de eventos para la comunicación entre el contenido de la página y el popup (usando chrome.runtime.sendMessage y chrome.runtime.onMessage) permite un bajo acoplamiento, ya que el código de la página y el popup pueden cambiar independientemente sin afectar su funcionamiento mutuo.    
* Django: En las vistas de Django, el uso de JsonResponse para responder a las solicitudes permite que el frontend (la extensión) esté desacoplado de la lógica del backend, ya que solo necesita recibir datos en formato JSON sin preocuparse por los detalles de implementación.    

**Alta Cohesión**    
* Extensión: Cada función tiene una única tarea específica, como detect_form, que se encarga exclusivamente de detectar la presencia de un formulario y enviar el mensaje correspondiente al popup.    
* Django: En el archivo de vistas, cada función (register_user, login_user, upload_resume) tiene una alta cohesión porque se enfocan en una tarea específica (registro, inicio de sesión, carga de currículum) y no incluyen funcionalidades no relacionadas.    

**Experto**    
* Extensión: La función create_dict_labels_inputs en content.js sigue el principio de "experto", ya que esta función utiliza los datos de labels y sus atributos para crear el diccionario {(texto del label) : (id del input asociado)}, una tarea que requiere conocer detalles de los elementos del formulario.    
* Django: En upload_resume, la función extract_content_pdf se encarga de extraer el contenido del PDF porque tiene el conocimiento especializado sobre cómo procesar el archivo PDF usando pdfplumber.    

**Creador**    
* Extensión: La función create_dict_labels_inputs actúa como creadora del diccionario que vincula labels con inputs, ya que esta función tiene acceso a los datos necesarios para crear esa estructura.    
* Django: En register_user, la función actúa como creadora del usuario Customer, pues recibe y valida los datos necesarios para crear la instancia de usuario.    

**Controlador**    
* Extensión: La función detect_form en content.js actúa como un controlador al detectar la presencia de un formulario, activar el popup, y enviar los datos necesarios al backend. Controla el flujo de datos y decide si se debe mostrar el popup.    
* Django: La función register_user actúa como un controlador al coordinar el proceso de validación, creación y respuesta al frontend para el registro de usuarios.    

**Polimorfismo**    
* Extensión: En content.js, el listener de mensajes (chrome.runtime.onMessage.addListener) utiliza una estructura condicional que permite manejar diferentes tipos de mensajes (SEND_MATCHED_DICT, set_login_status). Esto muestra un ejemplo de polimorfismo, donde la misma función maneja múltiples tipos de mensajes.    
* Django: En las vistas match_inputs_info_resume y match_inputs_info_resume_uploaded, el polimorfismo se evidencia al permitir que ambas funciones trabajen con diferentes tipos de currículums (almacenados y subidos), aunque su estructura y lógica de emparejamiento sean similares.     

**Fabricación Pura**    
* Extensión: La función clean_label es un ejemplo de fabricación pura, ya que realiza una tarea específica (limpieza de etiquetas) sin depender del estado de otros elementos del código. Solo toma un parámetro y devuelve un valor limpio.    
* Django: La función extract_content_pdf también es un ejemplo de fabricación pura, ya que toma la ruta de un archivo PDF, procesa el contenido y devuelve el texto extraído sin depender de estados externos.    

**Indirección**    
* Extensión: En el archivo content.js, el uso de chrome.runtime.sendMessage y chrome.runtime.onMessage permite la comunicación indirecta entre el contenido de la página y el popup. Esto es un ejemplo de indirección, ya que el popup y la página no se comunican directamente sino a través de la API de Chrome.    
* Django: En el manejo de usuarios en register_user, el código utiliza modelos (como Customer y Admin_Custom_User) para manejar los datos de los usuarios en lugar de interactuar directamente con la base de datos, lo que permite una capa de indirección.    

**Variaciones Protegidas**    
* Extensión: El código está diseñado para manejar diferentes tipos de mensajes en content.js (SEND_MATCHED_DICT, set_login_status), lo cual protege al código contra cambios futuros si se añaden nuevos mensajes, ya que la estructura condicional puede adaptarse sin modificar el flujo principal.    
* Django: La separación de match_inputs_info_resume y match_inputs_info_resume_uploaded permite que, si se agregan más tipos de currículums, cada uno pueda tener su propia lógica de procesamiento sin afectar a las otras funciones de emparejamiento. Esto protege al código de variaciones en el manejo de diferentes tipos de currículums.    

## 5.3. Clean Code

**Nombres Claros y Significativos**    
* Extensión: Los nombres de las funciones y variables son descriptivos. Por ejemplo, en content.js, las funciones detect_form, create_dict_labels_inputs, y get_first_visible_input son bastante claras en cuanto a su propósito. Los nombres de variables como matched_dict y dict_labels_inputs también describen bien su contenido.    
* Django: En las vistas de Django, los nombres de las funciones, como register_user, login_user, y upload_resume, indican claramente sus responsabilidades. Esto facilita entender el propósito de cada función sin necesidad de comentarios extensivos.    

**Funciones Pequeñas y Enfocadas**    
* Extensión: Cada función tiene un propósito específico y realiza una tarea en particular. Por ejemplo, clean_label solo se encarga de limpiar el texto de un label, y create_dict_labels_inputs crea un diccionario de etiquetas e inputs. Estas funciones son pequeñas y hacen solo una cosa, lo cual facilita su comprensión.    
* Django: En las vistas, cada función como register_user, login_user, y custom_logout_view se enfoca en un aspecto del flujo de autenticación de usuario, manteniéndose concisas y bien definidas en su propósito.    

**Evitar Comentarios Extensos e Innecesarios**     
* Extensión: No hay comentarios excesivos en el código de content.js, ya que la mayoría de las funciones son autoexplicativas. La estructura y nombres de las funciones hacen que los comentarios no sean necesarios.    
* Django: El código de Django también es en su mayoría autoexplicativo, aunque podría beneficiarse de algunos comentarios en áreas complejas como match_inputs_info_resume y match_inputs_info_resume_uploaded, donde se utilizan prompts complejos y procesamiento de respuestas de la API.    

**Principio DRY (Don’t Repeat Yourself)**
* Extensión: El código evita la duplicación en gran medida. Por ejemplo, el uso de create_dict_labels_inputs permite que el código reutilice el diccionario de etiquetas e inputs en varias partes sin tener que recrearlo.
* Django: La lógica de autenticación y de emparejamiento de inputs con currículums evita duplicación al dividirse en funciones específicas. La función match_inputs_info_resume se encarga de emparejar datos del currículum almacenado, mientras que match_inputs_info_resume_uploaded hace lo mismo para currículums subidos, manteniendo cada una su responsabilidad sin duplicar lógica innecesariamente.     

**Mantener la Cohesión y Reducir el Acoplamiento**    
* Extensión: La estructura de content.js es cohesiva, ya que cada parte del archivo se enfoca en una tarea específica relacionada con el formulario y el popup. El uso de chrome.runtime.sendMessage y chrome.runtime.onMessage reduce el acoplamiento entre el popup y el contenido de la página.    
* Django: Las vistas están diseñadas para manejar tareas específicas y se mantienen cohesionadas. Por ejemplo, la vista register_user solo se encarga de la lógica de registro, mientras que login_user solo maneja el inicio de sesión. Esto reduce el acoplamiento y hace que cada vista sea independiente.    

**Código Legible y Formateado Consistentemente**    
* Extensión y Django: El código está bien formateado en ambas secciones, con una estructura de sangría adecuada y organización en bloques lógicos. Las funciones y bloques de código están separados por líneas en blanco, lo que facilita la lectura y comprensión.    

**Manejo Claro de Errores***    
* Extensión: En popup.js, el manejo de errores se hace mediante alertas con SweetAlert cuando ocurre un error durante el registro, inicio de sesión, o la carga de currículum, mostrando mensajes claros al usuario.    
* Django: En las vistas de Django, los errores se manejan mediante JsonResponse con mensajes específicos. Por ejemplo, en register_user, se verifica si el email ya existe o si las contraseñas no coinciden, y se envían mensajes de error claros en la respuesta JSON.    

**Evitar el Uso de Números y Cadenas Mágicas**    
* Extensión: El código evita el uso de números y cadenas mágicas, aunque en algunos casos podría beneficiarse de constantes descriptivas. Por ejemplo, el valor true o false para el estado de inicio de sesión se almacena en localStorage con claves específicas, pero podría ser útil usar constantes para estos valores.    

**Minimizar el Alcance de las Variables**    
* Extensión: En content.js, las variables como matched_dict y dict_labels_inputs tienen un alcance local, lo cual ayuda a evitar problemas de alcance. Las variables se declaran dentro de las funciones en lugar de estar en el ámbito global.    
* Django: En las vistas de Django, las variables también están bien limitadas en su alcance. Por ejemplo, en register_user, las variables email, name, password, y confirm_password se limitan al contexto de la función.    

**Escribir Código Fácil de Probar**    
* Extensión: El código en content.js y popup.js está estructurado de manera que sería fácil de probar, especialmente funciones como create_dict_labels_inputs y clean_label, que no dependen de estados externos y pueden ser probadas de forma aislada.    
* Django: En Django, las vistas están organizadas de tal manera que las validaciones y la creación de usuarios en register_user pueden ser probadas de forma unitaria. El uso de JsonResponse en los puntos de error y éxito también facilita la verificación de resultados en pruebas automatizadas.    

**Separación de Consultas y Comandos**
* Extensión: El código respeta este principio. Las funciones que realizan actualizaciones, como detect_form (que cambia el estado de popup_opened) no devuelven valores, mientras que funciones como create_dict_labels_inputs devuelven datos sin cambiar el estado del programa.    
* Django: En check_customer_resume, la función consulta si el usuario tiene una hoja de vida, pero no altera el estado del sistema. Esto separa claramente las funciones de consulta y comando en la aplicación.    

**Evitar las Clases y Métodos Redundantes**    
* Extensión: El código no presenta clases innecesarias y se mantiene enfocado en funciones individuales que realizan tareas específicas.    
* Django: No hay clases innecesarias en las vistas de Django; solo se usan funciones que tienen una responsabilidad específica. El código se mantiene simple y evita la complejidad de clases adicionales cuando no son necesarias.    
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