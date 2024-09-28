# 1. Cono de la Incertidumbre .xls
[Bussiness_uncertainly.xlsx](https://github.com/user-attachments/files/17172123/Bussiness_uncertainly.xlsx)


# 2. Aspectos generales de la entrega
El propósito de este documento es tener un consenso entre los miembros del equipo de trabajo en el diseño de la arquitectura de software de la aplicación CV Manager. También tiene como objetivo aplicar algunos conceptos asociados al framework SCRUM. La arquitectura planteada en este documento se basa en los siguientes frentes:

●	Vista Lógica: visión desde los principales elementos y principios del diseño.

●	Vista Física: visión desde la distribución del procesamiento entre los dispositivos.



# 3. Evaluación sprint anterior

- Refinar la estimación de tiempos de las tareas, ya que algunas historias de usuario resultaron más complejas de lo esperado.
- Optimizar la asignación de tareas a cada miembro del equipo según sus fortalezas técnicas, para mejorar la eficiencia y velocidad de entrega.
- Revisar y reducir el tamaño de las historias de usuario para que sean más manejables dentro de un sprint.
- Incorporar más pruebas automatizadas en las áreas críticas del proyecto para reducir el tiempo de pruebas manuales.
- Aumentar la frecuencia de revisiones de código entre los miembros del equipo para detectar problemas de calidad o errores desde una etapa temprana.
- Optimizar las reuniones diarias de stand-up para enfocarse más en resolver bloqueos en lugar de simples reportes de estado.
- Mejorar la comunicación y coordinación con otros equipos para gestionar de forma efectiva las dependencias que afectan al sprint.

# 4. Planificación sprint actual
Toda la planificación se encuentra en el backlog y las weeklys reportadas hasta la fecha de hoja en la sección "Weekly meetings"

# 5. Aspectos estructurales y arquitectónicos de la solución 

## 5.1. Estilos arquitectónicos usados:

<img width="376" alt="{44ED8EDA-D3CB-45F5-8E45-E185165B6523}" src="https://github.com/user-attachments/assets/40d4fa64-5361-4a00-968e-512992b96f61">


## 5.2. Vista lógica - Diagrama de clases de diseño

![Class_diagram](https://github.com/user-attachments/assets/5d9057cf-7c85-47cf-8153-68facbe09ebb)


## 5.3. Vista lógica - Diagrama entidad - relación

<img width="499" alt="{C1E69A6D-2415-41C9-AF0F-A2CB23AD8FB8}" src="https://github.com/user-attachments/assets/377710a2-4adb-4031-804e-666fa34348a3">


## 5.3. Vista física - Diagrama de despliegue

![Deployment_diagram (1)](https://github.com/user-attachments/assets/549c9c60-85e3-436a-9403-9fc777160ee7)


# 5. Avances en cuanto a funcionalidad y demostración   
## Vista principal (Home)     
![Inicio y registro de usuarios](https://github.com/user-attachments/assets/296b96be-2c9e-42d6-9ed1-a7ec96aac83b)    
## Registro de usuario    

![registro de usuario](https://github.com/user-attachments/assets/82292f61-f9be-41db-a179-1c3b2cc6e2d6)
## Inicio de sesión    
![inicio de sesión](https://github.com/user-attachments/assets/7ba8a000-6a4d-4012-a59d-a1a63bd34d9d)
## Vista del usuario loggeado    
![Usuario loggeado](https://github.com/user-attachments/assets/3c59e633-82bd-452c-ad9a-833df87e80dd)
## Funcionalidad de cargar hoja de vida     
![subir hoja  de vida](https://github.com/user-attachments/assets/f9273ab9-e50b-44ef-b6fd-efafc17a89f7)
![Subir hoja de vida exitosamente](https://github.com/user-attachments/assets/961085c1-792b-4377-b16e-76e9623383cd)
## Funcionalidad de crear una hoja de vida    
![crear hoja de vida](https://github.com/user-attachments/assets/011be887-6c02-4fbe-91a5-b3909a8de0a1)
## Funcionalidad de detección de formularios    
![detección de formularios](https://github.com/user-attachments/assets/d41dd3ae-af4e-40f9-b269-7c72312e37a0)
![Formulario autocompletado](https://github.com/user-attachments/assets/8c605a82-ed6c-4cc1-a783-b42201d20b49)
![formulario](https://github.com/user-attachments/assets/ddb0e50c-b6aa-4ac6-9024-2eaf9498111a)
## Vista de información guardada en django    
### Documento previamente cargado    
![Documento guardado](https://github.com/user-attachments/assets/788e69c8-a3b6-41ec-a880-d78518a0a88e)
### Usuario que había sido registrado    
![usuario guardado](https://github.com/user-attachments/assets/2febba52-1f23-4885-84dc-c04d34b0e0dc)
### Hoja de vida creada    
![hoja de vida db](https://github.com/user-attachments/assets/a195cf0d-6f93-4eef-8833-bee534e65489)


# Conclusiones y lecciones aprendidas    
En conclusión, trabajar en este proyecto fue una experiencia desafiante pero enriquecedora. Al trabajar con nuevas tecnologías como extensiones de navegador, enfrentamos una curva de aprendizaje pronunciada, debido a todo el conocimiento adquirido en el proceso para llevar a cabo esta porción del reto. Al colaborar y compartir logramos avanzar de manera significativa. Entre las lecciones más importantes aprendidas, destacaríamos la importancia de la paciencia, la comunicación efectiva y el trabajo en equipo. Aprendimos a resolver problemas de forma colaborativa, investigar nuevas tecnologías y enfrentar errores inesperados con creatividad y perseverancia. Aunque comenzamos con poca experiencia, el esfuerzo compartido nos permitió desarrollar una extensión parcialmente funcional, con gran potencial y, sobre todo, ganar confianza e inspiración para abordar futuros proyectos.    

# Referencias

https://docs.djangoproject.com/en/5.1/topics/auth/customizing/    
https://developer.chrome.com/docs/extensions/get-started?hl=es-419    
https://www.sbert.net/docs/sentence_transformer/pretrained_models.html

