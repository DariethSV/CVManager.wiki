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

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Word.Document>
<meta name=Generator content="Microsoft Word 15">
<meta name=Originator content="Microsoft Word 15">
<link rel=File-List
href="file:///C:/Users/Lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<link rel=themeData
href="file:///C:/Users/Lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_themedata.thmx">
<link rel=colorSchemeMapping
href="file:///C:/Users/Lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_colorschememapping.xml">
<!--[if gte mso 9]><xml>
 <w:WordDocument>
  <w:View>Normal</w:View>
  <w:Zoom>0</w:Zoom>
  <w:TrackMoves/>
  <w:TrackFormatting/>
  <w:HyphenationZone>21</w:HyphenationZone>
  <w:PunctuationKerning/>
  <w:ValidateAgainstSchemas/>
  <w:SaveIfXMLInvalid>false</w:SaveIfXMLInvalid>
  <w:IgnoreMixedContent>false</w:IgnoreMixedContent>
  <w:AlwaysShowPlaceholderText>false</w:AlwaysShowPlaceholderText>
  <w:DoNotPromoteQF/>
  <w:LidThemeOther>ES-CO</w:LidThemeOther>
  <w:LidThemeAsian>X-NONE</w:LidThemeAsian>
  <w:LidThemeComplexScript>X-NONE</w:LidThemeComplexScript>
  <w:Compatibility>
   <w:BreakWrappedTables/>
   <w:SnapToGridInCell/>
   <w:WrapTextWithPunct/>
   <w:UseAsianBreakRules/>
   <w:DontGrowAutofit/>
   <w:SplitPgBreakAndParaMark/>
   <w:EnableOpenTypeKerning/>
   <w:DontFlipMirrorIndents/>
   <w:OverrideTableStyleHps/>
  </w:Compatibility>
  <w:DoNotOptimizeForBrowser/>
  <m:mathPr>
   <m:mathFont m:val="Cambria Math"/>
   <m:brkBin m:val="before"/>
   <m:brkBinSub m:val="&#45;-"/>
   <m:smallFrac m:val="off"/>
   <m:dispDef/>
   <m:lMargin m:val="0"/>
   <m:rMargin m:val="0"/>
   <m:defJc m:val="centerGroup"/>
   <m:wrapIndent m:val="1440"/>
   <m:intLim m:val="subSup"/>
   <m:naryLim m:val="undOvr"/>
  </m:mathPr></w:WordDocument>
</xml><![endif]--><!--[if gte mso 9]><xml>
 <w:LatentStyles DefLockedState="false" DefUnhideWhenUsed="false"
  DefSemiHidden="false" DefQFormat="false" DefPriority="99"
  LatentStyleCount="376">
  <w:LsdException Locked="false" Priority="0" QFormat="true" Name="Normal"/>
  <w:LsdException Locked="false" Priority="9" QFormat="true" Name="heading 1"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 2"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 3"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 4"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 5"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 6"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 7"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 8"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 9"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 9"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 1"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 2"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 3"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 4"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 5"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 6"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 7"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 8"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 9"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footnote text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="header"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footer"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index heading"/>
  <w:LsdException Locked="false" Priority="35" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="caption"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="table of figures"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="envelope address"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="envelope return"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footnote reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="line number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="page number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="endnote reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="endnote text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="table of authorities"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="macro"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="toa heading"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 5"/>
  <w:LsdException Locked="false" Priority="10" QFormat="true" Name="Title"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Closing"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Signature"/>
  <w:LsdException Locked="false" Priority="1" SemiHidden="true"
   UnhideWhenUsed="true" Name="Default Paragraph Font"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Message Header"/>
  <w:LsdException Locked="false" Priority="11" QFormat="true" Name="Subtitle"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Salutation"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Date"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text First Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text First Indent 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Note Heading"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Block Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Hyperlink"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="FollowedHyperlink"/>
  <w:LsdException Locked="false" Priority="22" QFormat="true" Name="Strong"/>
  <w:LsdException Locked="false" Priority="20" QFormat="true" Name="Emphasis"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Document Map"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Plain Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="E-mail Signature"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Top of Form"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Bottom of Form"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal (Web)"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Acronym"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Address"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Cite"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Code"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Definition"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Keyboard"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Preformatted"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Sample"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Typewriter"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Variable"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal Table"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation subject"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="No List"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Contemporary"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Elegant"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Professional"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Subtle 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Subtle 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Balloon Text"/>
  <w:LsdException Locked="false" Priority="39" Name="Table Grid"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Theme"/>
  <w:LsdException Locked="false" SemiHidden="true" Name="Placeholder Text"/>
  <w:LsdException Locked="false" Priority="1" QFormat="true" Name="No Spacing"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 1"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 1"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 1"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 1"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 1"/>
  <w:LsdException Locked="false" SemiHidden="true" Name="Revision"/>
  <w:LsdException Locked="false" Priority="34" QFormat="true"
   Name="List Paragraph"/>
  <w:LsdException Locked="false" Priority="29" QFormat="true" Name="Quote"/>
  <w:LsdException Locked="false" Priority="30" QFormat="true"
   Name="Intense Quote"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 1"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 1"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 1"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 1"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 1"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 2"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 2"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 2"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 2"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 2"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 2"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 2"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 3"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 3"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 3"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 3"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 3"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 3"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 3"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 4"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 4"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 4"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 4"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 4"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 4"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 4"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 5"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 5"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 5"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 5"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 5"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 5"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 5"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 6"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 6"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 6"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 6"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 6"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 6"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 6"/>
  <w:LsdException Locked="false" Priority="19" QFormat="true"
   Name="Subtle Emphasis"/>
  <w:LsdException Locked="false" Priority="21" QFormat="true"
   Name="Intense Emphasis"/>
  <w:LsdException Locked="false" Priority="31" QFormat="true"
   Name="Subtle Reference"/>
  <w:LsdException Locked="false" Priority="32" QFormat="true"
   Name="Intense Reference"/>
  <w:LsdException Locked="false" Priority="33" QFormat="true" Name="Book Title"/>
  <w:LsdException Locked="false" Priority="37" SemiHidden="true"
   UnhideWhenUsed="true" Name="Bibliography"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="TOC Heading"/>
  <w:LsdException Locked="false" Priority="41" Name="Plain Table 1"/>
  <w:LsdException Locked="false" Priority="42" Name="Plain Table 2"/>
  <w:LsdException Locked="false" Priority="43" Name="Plain Table 3"/>
  <w:LsdException Locked="false" Priority="44" Name="Plain Table 4"/>
  <w:LsdException Locked="false" Priority="45" Name="Plain Table 5"/>
  <w:LsdException Locked="false" Priority="40" Name="Grid Table Light"/>
  <w:LsdException Locked="false" Priority="46" Name="Grid Table 1 Light"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark"/>
  <w:LsdException Locked="false" Priority="51" Name="Grid Table 6 Colorful"/>
  <w:LsdException Locked="false" Priority="52" Name="Grid Table 7 Colorful"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 1"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 1"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 1"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 2"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 2"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 2"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 3"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 3"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 3"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 4"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 4"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 4"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 5"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 5"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 5"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 6"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 6"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 6"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="46" Name="List Table 1 Light"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark"/>
  <w:LsdException Locked="false" Priority="51" Name="List Table 6 Colorful"/>
  <w:LsdException Locked="false" Priority="52" Name="List Table 7 Colorful"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 1"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 1"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 1"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 2"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 2"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 2"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 3"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 3"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 3"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 4"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 4"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 4"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 5"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 5"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 5"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 6"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 6"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 6"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Mention"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Smart Hyperlink"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Hashtag"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Unresolved Mention"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Smart Link"/>
 </w:LatentStyles>
</xml><![endif]-->
<style>
<!--
 /* Font Definitions */
 @font-face
	{font-family:Wingdings;
	panose-1:5 0 0 0 0 0 0 0 0 0;
	mso-font-charset:2;
	mso-generic-font-family:auto;
	mso-font-pitch:variable;
	mso-font-signature:0 268435456 0 0 -2147483648 0;}
@font-face
	{font-family:"Cambria Math";
	panose-1:2 4 5 3 5 4 6 3 2 4;
	mso-font-charset:0;
	mso-generic-font-family:roman;
	mso-font-pitch:variable;
	mso-font-signature:-536869121 1107305727 33554432 0 415 0;}
 /* Style Definitions */
 p.MsoNormal, li.MsoNormal, div.MsoNormal
	{mso-style-unhide:no;
	mso-style-qformat:yes;
	mso-style-parent:"";
	margin:0cm;
	mso-pagination:none;
	font-size:10.0pt;
	font-family:"Times New Roman",serif;
	mso-fareast-font-family:"Times New Roman";
	mso-ansi-language:EN;
	mso-fareast-language:ES-MX;}
.MsoChpDefault
	{mso-style-type:export-only;
	mso-default-props:yes;
	font-size:10.0pt;
	mso-ansi-font-size:10.0pt;
	mso-bidi-font-size:10.0pt;
	mso-ansi-language:EN;
	mso-fareast-language:ES-MX;}
.MsoPapDefault
	{mso-style-type:export-only;
	mso-pagination:none;}
@page WordSection1
	{size:612.0pt 792.0pt;
	margin:70.85pt 3.0cm 70.85pt 3.0cm;
	mso-header-margin:36.0pt;
	mso-footer-margin:36.0pt;
	mso-paper-source:0;}
div.WordSection1
	{page:WordSection1;}
 /* List Definitions */
 @list l0
	{mso-list-id:92484682;
	mso-list-template-ids:1296875966;}
@list l0:level1
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:36.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Symbol;}
@list l0:level2
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:72.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:"Courier New";
	mso-bidi-font-family:"Times New Roman";}
@list l0:level3
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:108.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l0:level4
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:144.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l0:level5
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:180.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l0:level6
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:216.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l0:level7
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:252.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l0:level8
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:288.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l0:level9
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:324.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l1
	{mso-list-id:576137559;
	mso-list-template-ids:1367489558;}
@list l1:level1
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:36.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Symbol;}
@list l1:level2
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:72.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:"Courier New";
	mso-bidi-font-family:"Times New Roman";}
@list l1:level3
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:108.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l1:level4
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:144.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l1:level5
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:180.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l1:level6
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:216.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l1:level7
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:252.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l1:level8
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:288.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l1:level9
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:324.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l2
	{mso-list-id:582494441;
	mso-list-template-ids:1670154246;}
@list l2:level1
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:36.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Symbol;}
@list l2:level2
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:72.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:"Courier New";
	mso-bidi-font-family:"Times New Roman";}
@list l2:level3
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:108.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l2:level4
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:144.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l2:level5
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:180.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l2:level6
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:216.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l2:level7
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:252.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l2:level8
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:288.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l2:level9
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:324.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l3
	{mso-list-id:1365517442;
	mso-list-template-ids:1785778696;}
@list l3:level1
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:36.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Symbol;}
@list l3:level2
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:72.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:"Courier New";
	mso-bidi-font-family:"Times New Roman";}
@list l3:level3
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:108.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l3:level4
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:144.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l3:level5
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:180.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l3:level6
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:216.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l3:level7
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:252.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l3:level8
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:288.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l3:level9
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:324.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l4
	{mso-list-id:1533834882;
	mso-list-template-ids:2060216576;}
@list l4:level1
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:36.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Symbol;}
@list l4:level2
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:72.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:"Courier New";
	mso-bidi-font-family:"Times New Roman";}
@list l4:level3
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:108.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l4:level4
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:144.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l4:level5
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:180.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l4:level6
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:216.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l4:level7
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:252.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l4:level8
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:288.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l4:level9
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:324.0pt;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
ol
	{margin-bottom:0cm;}
ul
	{margin-bottom:0cm;}
-->
</style>
<!--[if gte mso 10]>
<style>
 /* Style Definitions */
 table.MsoNormalTable
	{mso-style-name:"Tabla normal";
	mso-tstyle-rowband-size:0;
	mso-tstyle-colband-size:0;
	mso-style-noshow:yes;
	mso-style-priority:99;
	mso-style-parent:"";
	mso-padding-alt:0cm 5.4pt 0cm 5.4pt;
	mso-para-margin:0cm;
	mso-pagination:none;
	font-size:10.0pt;
	font-family:"Times New Roman",serif;
	mso-ansi-language:EN;
	mso-fareast-language:ES-MX;}
</style>
<![endif]-->
</head>

<body lang=ES-CO style='tab-interval:35.4pt;word-wrap:break-word'>
<!--StartFragment-->


Resumen de la arquitectura
--
Tipo Aplicación: | Web (Extensión de navegador)
Estilo Arquitectónico: | Client/Server (Implementación):         Descripción: Separa el sistema         en cliente (extensión del navegador) y servidor (donde se almacenan y         procesan los datos).     Aplicación: La extensión de         navegador (cliente) interactúa con un servidor centralizado que         contiene la lógica de negocio, las configuraciones, y los mapeos de los         formularios de diferentes plataformas de empleo. El servidor responde         con la información necesaria para autocompletar los formularios.     Implicación: Centraliza la lógica         del negocio y facilita las actualizaciones, dado que los cambios se         gestionan solo en el servidor sin afectar al cliente.        Layered (Estructura):         Descripción: El sistema está         organizado en capas que separan las responsabilidades en módulos como         la presentación, el acceso a datos, y la lógica de negocio.     Aplicación: La arquitectura         del servidor está organizada en capas que incluyen el manejo de datos,         procesamiento de solicitudes de autocompletado y las interacciones con         la base de datos.     Implicación: Esta separación         facilita el mantenimiento y escalabilidad del sistema al gestionar cada         capa de manera independiente.        Component-Based (Estructura):         Descripción: El sistema está         dividido en componentes independientes que permiten que cada         funcionalidad sea modular y extensible.     Aplicación: Cada funcionalidad         (autocompletado, carga de hojas de vida, selección de la hoja de vida         activa) está desarrollada como un módulo independiente, permitiendo         añadir o modificar funcionalidades sin afectar al resto del sistema.     Implicación: Permite un         desarrollo flexible y modular, facilitando la reutilización y         mantenimiento de componentes.
Lenguaje programación | Python, JSON,   CSS, HTML, JavaScript
Aspectos técnicos | Base   de Datos:       SQLite (para almacenamiento ligero y        de rápido acceso en el servidor).      Modelos   de Datos:       Se utiliza Resume_Uploaded para        almacenar la ruta y contenido extraído de hojas de vida en PDF.    En el modelo Customer, se agregaron        los campos resume_used y resume_uploaded_used para gestionar si el        usuario selecciona una hoja de vida creada o una cargada desde PDF.      Procesamiento   de Textos y Similaridad:       Uso de cosine similarity y técnicas de        NLP para mapear los campos del formulario con la información de la hoja        de vida.    Reemplazo del método de embeddings        para autocompletar con el modelo gemma2-9b-it de Groq, que utiliza        prompts personalizados para asociar los labels del formulario con los        campos de la hoja de vida.      Compatibilidad   con PDF:       La extensión permite cargar hojas de        vida en PDF, las cuales son procesadas y sus contenidos son extraídos y        asociados a los formularios de manera automatizada.
Frameworks | Django   (Back-end para la gestión de datos y lógica de negocio)



<!--EndFragment-->
</body>

</html>



## 4.2. Vista lógica - Diagrama de clases de implementación

![Class_diagram](https://github.com/user-attachments/assets/5d9057cf-7c85-47cf-8153-68facbe09ebb)


## 4.3. Vista física - Diagrama de despliegue

![Deployment_diagram (1)](https://github.com/user-attachments/assets/549c9c60-85e3-436a-9403-9fc777160ee7)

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