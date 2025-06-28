# Requerimientos Funcionales y Requerimientos No Funcionales

## Descripción General del Requerimiento

Los usuarios del sistema tendrán la capacidad de realizar las diferentes acciones de crear, visualizar, modificar, eliminar, listar, buscar, generar reportes y demás acciones descritas más adelante sobre las bitácoras, los usuarios, agendamientos de visitas, observaciones, seguimiento a las bitácoras y documentos subidos al sistema; dependiendo del rol que ocupen en el sistema.

---

## Requerimientos Funcionales

### Tabla de Caracterización - Actores del Sistema

| **ID**     | **NOMBRES**                   |
|------------|-------------------------------|
| SU_ADMIN   | Super Administrador           |
| APR        | Aprendiz                      |
| INSDS      | Instructor de seguimiento     |

---

### Requerimientos Funcionales RF – Actor `SU_ADMIN`


| **ID** | **Requerimiento** | **Descripción** |
|--------|-------------------|------------------|
| RFSU_ADMIN01 | Ingresar al sistema | El sistema debe de estar en la capacidad de permitir el acceso al sistema por medio de contraseña y usuario de ser correctos, sino son correctos el sistema denegara el acceso
| RFSU_ADMIN02 | Crear usuarios | Crear nuevos usuarios ingresando todos los datos personales, de formación y empresa. |
| RFSU_ADMIN03 | Visualizar usuarios | El sistema debe de mostrar un formulario detallado del usuario solicitado con toda la información almacenados en la base de datos. |
| RFSU_ADMIN04 | Modificar usuarios | El sistema debe de mostrar un formulario con toda la información contenida en la base de datos del usuario solicitado para luego modificar los campos necesarios. |
| RFSU_ADMIN05 | Eliminar usuarios | El sistema proporcionar la capacidad de buscar el usuario solicitado a través de su número de identificación, para luego eliminarlo de la base de datos. |
| RFSU_ADMIN06 | Buscar usuarios | Filtrar usuarios por documento, ficha, nombre o teléfono. |
| RFSU_ADMIN07 | Listar usuarios | El sistema debe tener la capacidad de listar todos los usuarios almacenados en la base de datos en una tabla dinámica. Además, la capacidad de listar usuarios depende del rol del usuario que realiza la búsqueda. |
| RFSU_ADMIN08 | Subir fichas | El sistema debe de tener la capacidad de poder cargar las fichas al sistema y guarda la información en la base de datos. |
| RFSU_ADMIN09 | Visualizar fichas | El sistema debe de estar en la capacidad de mostrar una tabla dinámica con la toda información de los usuarios que están relacionados a una ficha. |
| RFSU_ADMIN10 | Modificar fichas | El sistema debe de estar en la capacidad de permitir modificar la tabla dinámica en la que se muestra la ficha y los datos de la misma ficha. |
| RFSU_ADMIN11 | Eliminar fichas | El sistema debe de estar en la capacidad de proporcionar un botón de eliminación que elimine de la base de datos a la ficha completa. |
| RFSU_ADMIN12 | Archivar fichas | El sistema debe de permitir asignarle a una ficha el estado de archivado con el fin de que al cargar el sistema no se traiga toda la información de las fichas, sino las que están activas y las archivadas solo su dirección, para optimizar la gestión de esta del aplicativo. |
| RFSU_ADMIN13 | Subir bitácora | El sistema debe de mostrar un formulario para subir la bitácora realizada por el aprendiz con la fecha de entrega al sistema, en el que tipo de la bitácora puede ser en imagen, Excel, pdf o Word. |
| RFSU_ADMIN14 | Visualizar bitácoras | El sistema debe de mostrar un formulario con la información de la bitácora entregada. |
| RFSU_ADMIN15 | Modificar bitácoras | El sistema debe de mostrar un formulario con toda la información de la bitácora entregada y un botón para subir la nueva bitácora modificada y además permitir agregar una observación. |
| RFSU_ADMIN16 | Solicitar corrección de bitácora | El sistema debe de notificar al aprendiz que debe subir nuevamente la bitácora corregida habilitando el espacio para subir la bitácora. |
| RFSU_ADMIN17 | Eliminar bitácoras | El sistema debe de mostrar un botón de eliminación para eliminar la bitácora de la base de datos. |
| RFSU_ADMIN18 | Listar bitácoras | El sistema debe de estar en la capacidad de listar los todos los seguimientos a las bitácoras relacionadas con un aprendiz mostrándolo los en una tabla dinámica. |
| RFSU_ADMIN19 | Crear observaciones | El sistema debe estar en la capacidad de permitir realizar observaciones de tipo texto sin límite, con fecha de creación y un estado de visibilidad. |
| RFSU_ADMIN20 | Visualizar observaciones | El sistema debe estar en la capacidad de visualizar las observaciones realizadas como otorgar visibilidad de estas a los aprendices. |
| RFSU_ADMIN21 | Modificar observaciones | El sistema debe estar en la capacidad de modificar las observaciones realizadas. |
| RFSU_ADMIN22 | Eliminar observaciones | El sistema debe de mostrar un botón para eliminar la observación. |
| RFSU_ADMIN23 | Solicitar visita | Crear solicitud de visita y notificar por correo. |
| RFSU_ADMIN24 | Modificar visita | El sistema permitirá modificar los datos de la solicitud de la visita antes de enviarse por correo. |
| RFSU_ADMIN25 | Notificar confirmación de visita | El sistema estar en la capacidad de enviar una notificación al aprendiz si la visita es acepta y agenda en el sistema; esta confirmación debe contener los detalles de la visita, como fecha, hora, tipo de visita y demás información relevante. |
| RFSU_ADMIN26 | Agendar visitas | Completar formulario para agendar visitas con todos los datos necesarios. |
| RFSU_ADMIN27 | Visualizar agendamiento | El sistema debe de mostrar un formulario con toda la información del agendamiento de visita de seguimiento al aprendiz. |
| RFSU_ADMIN28 | Ver agendamientos en calendario | El sistema debe de mostrar un calendario con todos los agendamientos de visita de los aprendices. |
| RFSU_ADMIN29 | Sincronizar con Google Calendar | El sistema debe estar en la capacidad de sincronizar los agentamientos del calendario del sistema al calendario de Google del instructor. |
| RFSU_ADMIN30 | Modificar agendamiento | El sistema debe de mostrar un formulario con toda la información del agendamiento de visita de seguimiento para luego modificar los campos necesarios. |
| RFSU_ADMIN31 | Eliminar agendamiento | El sistema debe de mostrar un botón para la eliminación del agendamiento de la visita de seguimientos en la base de datos. |
| RFSU_ADMIN32 | Cambiar estado de visita | El sistema debe de estar en la capacidad de permitir cambiar el estado de a la visita entre los estados realizado, no realizado y cancelado dependiendo si la visita se realizó o no o si fue cancelada. |
| RFSU_ADMIN33 | Mostrar visitas por aprendiz | El sistema debe ser capaz de mostrar un apartado dentro del perfil del aprendiz, con todas las visitas relacionados con el aprendiz. |
| RFSU_ADMIN34 | Subir documentos de certificación | Cargar documentos requeridos para la certificación del aprendiz. |
| RFSU_ADMIN35 | Visualizar documentos | El sistema debe estar en la capacidad de permitir visualizar los documentos subidos por el aprendiz para la certificación. |
| RFSU_ADMIN36 | Modificar documentos | El sistema debe estar en la capacidad de permitir modificar los documentos subidos por el aprendiz para la certificación. |
| RFSU_ADMIN37 | Eliminar documentos | El sistema debe estar en la capacidad de permitir eliminar los documentos subidos por el aprendiz para la certificación. |
| RFSU_ADMIN38 | Agregar fecha de envío | El sistema debe estar en la capacidad de permitir programar o agregar una fecha de envió de documentos a certificación el cual es puesta por instructor evaluador. |
| RFSU_ADMIN39 | Ver fecha de envío | El sistema debe mostrar la fecha de envío de documentos a los a los aprendices de una ficha como por otro usuario que tenga acceso a la ficha. |
| RFSU_ADMIN40 | Notificar certificación | El sistema debe de estar en la capacidad de enviar una notificación a todos los aprendices de una ficha informado que sus documentos fueron enviados a certificación. |
| RFSU_ADMIN41 | Generar reportes generales | Crear reportes filtrables descargables en PDF o Excel. |
| RFSU_ADMIN42 | Reporte de aprendices sin visitas | El sistema debe de estar en la capacidad de generar un reporte sobre todos los aprendices de las fichas relacionados a usuario, que no hayan pedido una visita en un periodo de tiempo de 2 meses o determinado por evaluador. |
| RFSU_ADMIN43 | Reporte de visitas no realizadas | Listar agendamientos no ejecutados para priorización. |
| RFSU_ADMIN44 | Reporte GFPI_F | Generar informe GFPI_F de planeación, seguimiento y evaluación. |
| RFSU_ADMIN45 | Ver reporte GFPI_F | El sistema debe de estar en la capacidad de visualizar los reportes GFPI_F realizado a un aprendiz. |
| RFSU_ADMIN46 | Modificar GFPI_F | El sistema debe de estar en la capacidad de mostrar un formulario con toda la información contenida en un   el reporte GFPI_F realizado permitiendo editar su información. |
| RFSU_ADMIN47 | Eliminar GFPI_F | El sistema debe de mostrar un botón de eliminación para eliminar un reporte GFPI_F seleccionado. |
| RFSU_ADMIN48 | Ruta de aprendices por zona | El sistema debe de estar en la capacidad de generar en una lista una ruta para ir entre un punto A y B y que este considere pasar sobre ciertos puntos seleccionados. |
| RFSU_ADMIN49 | Subir firma electrónica | El sistema debe de estar en la capacidad de captar un pdf con la firma para el diligenciamiento de los documentos que lo necesiten. |
| RFSU_ADMIN50 | Descargar documentos | El sistema de permitir descargar los documentos subidos en el sistema, dependiendo de su rol. |
| RFSU_ADMIN51 | Descargar certificados por ficha | El sistema debe permitir descargar en comprimible una carpeta con el nombre y número de programa de formación, con subcarpetas con los nombres de los aprendices relacionados a la ficha, donde cada carpeta contiene los documentos de certificación. |
| RFSU_ADMIN52 | Salir del sistema | El sistema debe de contar con un botón para salir del sistema. |

| ID      | Requerimiento               | Descripción                                                                                                         |
|---------|-----------------------------|---------------------------------------------------------------------------------------------------------------------|
| RFAPR01 | Ingresar al sistema         | El sistema debe estar en la capacidad de permitir el acceso al sistema por medio de contraseña y usuario de ser correctos, sino son correctos el sistema denegara el acceso |
| RFAPR02 | Visualizar datos de su cuenta | El sistema debe mostrar un formulario con toda la información de la cuenta del usuario                             |
| RFAPR03 | Modificar datos de su cuenta | El sistema debe de mostrar un formulario con toda la información de la cuenta del usuario, con la habilitación de los campos para realizar la edición |
| RFAPR04 | Solicitar visita | El sistema debe mostrar un formulario para solicitar una visita con: nombre del aprendiz, número de ficha, fecha, número y nombre del programa de formación. Luego debe enviarse por correo y notificar al instructor. |
| RFAPR05 | Modificar visita | El sistema permitirá modificar los datos de la solicitud de la visita antes de ser enviada por correo. |
| RFAPR06 | Visualizar observaciones | El sistema mostrará las observaciones visibles realizadas por el instructor. |
| RFAPR07 | Subir bitácora al sistema | El sistema debe mostrar un formulario para subir la bitácora realizada por el aprendiz, con fecha de entrega y en formatos como imagen, Excel, PDF o Word. |
| RFAPR08 | Listar bitácoras | El sistema estará en la capacidad de mostrar una lista con todas las bitácoras ya subidas por el aprendiz. |
| RFAPR09 | Visualizar bitácoras entregadas | El sistema debe mostrar un formulario con la información de la bitácora entregada. |
| RFAPR10 | Modificar bitácoras entregadas | El sistema debe mostrar un formulario con la información de la bitácora entregada, permitir subir una versión modificada y agregar observaciones. |
| RFAPR11 | Subir documentos para certificación | El sistema debe permitir subir los documentos necesarios para certificación: carta laboral, prueba TyT, certificado APE SENA, documento de identidad, evidencia de carnet destruido y seguimiento etapa productiva. |
| RFAPR12 | Visualizar documentos subidos para certificación | El sistema debe permitir visualizar los documentos subidos para la certificación. |
| RFAPR13 | Modificar documentos subidos para certificación | El sistema debe permitir modificar los documentos subidos por el aprendiz para la certificación. |
| RFAPR14 | Visualizar fecha de envío de documentos | El sistema debe mostrar la fecha de envío de documentos de certificación de los aprendices de una ficha al área correspondiente. |
| RFAPR15 | Descargar documentos | El sistema debe permitir descargar los documentos subidos, dependiendo del rol del usuario. |
| RFAPR16 | Subir firma electrónica | El sistema debe estar en la capacidad de captar un PDF con la firma para diligenciamiento de documentos. |
| RFAPR17 | Salir del sistema | El sistema debe contar con un botón para salir del sistema. |

| ID | REQUERIMIENTO | DESCRIPCIÓN |
|----|---------------|-------------|
| RFINSDS01 | Ingresar al sistema | El sistema debe permitir el acceso mediante usuario y contraseña válidos. En caso contrario, debe denegar el acceso. |
| RFINSDS02 | Visualizar datos de su cuenta | El sistema debe mostrar un formulario con toda la información de la cuenta del usuario. |
| RFINSDS03 | Modificar datos de su cuenta | El sistema debe mostrar un formulario con la información de la cuenta del usuario, habilitando los campos para edición. |
| RFINSDS04 | Subir fichas al sistema | El sistema debe permitir cargar fichas y almacenar su información en la base de datos. |
| RFINSDS05 | Visualizar fichas | El sistema debe mostrar una tabla dinámica con la información de los usuarios relacionados a una ficha. |
| RFINSDS06 | Modificar fichas | El sistema debe permitir modificar la tabla dinámica que muestra la ficha. |
| RFINSDS07 | Archivar fichas | El sistema debe permitir asignar el estado "archivado" a una ficha para optimizar la gestión de la información activa. |
| RFINSDS08 | Listar los aprendices | El sistema debe listar todos los aprendices relacionados con las fichas del instructor en una tabla dinámica. |
| RFINSDS09 | Buscar usuarios | El sistema debe listar usuarios según criterios: tipo/documento, número ficha, nombre/apellido, teléfono; respetando roles. |
| RFINSDS10 | Crear aprendiz | El sistema debe permitir crear un usuario aprendiz con datos como nombre, documento, ficha, empresa, entre otros. |
| RFINSDS11 | Visualizar datos del aprendiz | El sistema debe mostrar un formulario con toda la información del aprendiz solicitado. |
| RFINSDS12 | Modificar datos del aprendiz | El sistema debe mostrar un formulario editable con la información del aprendiz. |
| RFINSDS13 | Visualizar bitácoras entregadas | El sistema debe mostrar un formulario con la información de la bitácora entregada. |
| RFINSDS14 | Solicitar bitácora corregida | El sistema debe notificar al aprendiz para subir una nueva versión de la bitácora. |
| RFINSDS15 | Listar las bitácoras | El sistema debe listar todos los seguimientos a bitácoras de un aprendiz en una tabla dinámica. |
| RFINSDS16 | Crear observaciones | El sistema debe permitir crear observaciones de texto sin límite, con fecha de creación. |
| RFINSDS17 | Visualizar observaciones | El sistema debe permitir visualizar observaciones y otorgar visibilidad a los aprendices. |
| RFINSDS18 | Modificar observaciones | El sistema debe permitir modificar las observaciones realizadas. |
| RFINSDS19 | Eliminar observaciones | El sistema debe mostrar un botón para eliminar una observación. |
| RFINSDS20 | Notificar confirmación de visita | El sistema debe notificar al aprendiz cuando una visita es aceptada, incluyendo sus detalles. |
| RFINSDS21 | Agendar visitas | El sistema debe contar con un formulario para agendar visitas y almacenar los datos correspondientes. |
| RFINSDS22 | Agendar visitas en Google Calendar | El sistema debe sincronizar agendamientos con el calendario de Google del instructor. |
| RFINSDS23 | Visualizar agendamiento | El sistema debe mostrar un formulario con la información del agendamiento de visita. |
| RFINSDS24 | Visualizar agendamientos en calendario | El sistema debe mostrar un calendario con todas las visitas agendadas. |
| RFINSDS25 | Modificar agendamiento de visita | El sistema debe mostrar un formulario editable con la información del agendamiento. |
| RFINSDS26 | Eliminar agendamiento de visita | El sistema debe permitir eliminar el agendamiento de visita en la base de datos. |
| RFINSDS27 | Cambiar estado de la visita | El sistema debe permitir cambiar el estado de la visita (realizado, no realizado, cancelado). |
| RFINSDS28 | Mostrar visitas | El sistema debe mostrar todas las visitas relacionadas al aprendiz en su perfil. |
| RFINSDS29 | Visualizar documentos para certificación | El sistema debe permitir visualizar los documentos subidos por el aprendiz. |
| RFINSDS30 | Agregar fecha de envío de documentos | El sistema debe permitir programar una fecha de envío de documentos por parte del instructor. |
| RFINSDS31 | Visualizar fecha de envío de documentos | El sistema debe mostrar la fecha de envío de documentos a los aprendices. |
| RFINSDS32 | Notificar confirmación de certificación | El sistema debe notificar a todos los aprendices de una ficha sobre el envío de sus documentos. |
| RFINSDS33 | Generar reportes | El sistema debe generar reportes según datos seleccionados y filtros aplicados, exportables a PDF o Excel. |
| RFINSDS34 | Reporte de aprendices sin visitas | El sistema debe generar un reporte de aprendices sin visitas en 2 meses (o tiempo definido por el evaluador). |
| RFINSDS35 | Reporte de agendamientos pasados | El sistema debe generar un reporte de aprendices con visitas agendadas no realizadas. |
| RFINSDS36 | Reporte GFPI_F | El sistema debe generar el reporte GFPI_F para uno o varios aprendices, incluyendo planeación, seguimiento y evaluación. |
| RFINSDS37 | Visualizar reporte GFPI_F | El sistema debe permitir visualizar los reportes GFPI_F realizados. |
| RFINSDS38 | Modificar reporte GFPI_F | El sistema debe permitir editar un reporte GFPI_F existente. |
| RFINSDS39 | Eliminar reporte GFPI_F | El sistema debe permitir eliminar un reporte GFPI_F. |
| RFINSDS40 | Generar ruta de aprendices por zona | El sistema debe generar una ruta entre puntos considerando la ubicación de los aprendices. |
| RFINSDS41 | Subir firma electrónica | El sistema debe permitir subir un PDF con la firma para diligenciar documentos. |
| RFINSDS42 | Descargar documentos | El sistema debe permitir descargar documentos subidos, según el rol del usuario. |
| RFINSDS43 | Descargar documentos de certificación por ficha | El sistema debe permitir descargar carpetas comprimidas por ficha, con subcarpetas por aprendiz. |
| RFINSDS44 | Salir del sistema | El sistema debe contar con un botón para cerrar sesión. |

# Requerimientos No Funcionales (RNF)

| ID     | REQUERIMIENTO                            | DESCRIPCIÓN |
|--------|------------------------------------------|-------------|
| RNF01  | Interfaz responsiva                      | El sistema debe estar en la capacidad de ajustar las dimensiones de las interfaces según la visualización de los dispositivos (computadoras, tablets, dispositivos móviles). |
| RNF02  | Imagen corporativa de la empresa         | El sistema debe contener dentro de las interfaces principales las imágenes alusivas del SENA. |
| RNF03  | Tipografías y tamaño de la letra         | El sistema debe contar con un tipo y tamaño de letra determinado y coherente con la información suministrada. |
| RNF04  | Usabilidad y navegabilidad del sistema   | Facilidad del uso de menús, apartados de información, lecturas sencillas sin necesidad de ayuda o lectura de los manuales de uso. |
| RNF05  | Portabilidad                             | El sistema debe estar en la capacidad de ejecutarse en dispositivos móviles y web. |
| RNF06  | Seguridad                                 | El sistema debe contar con la verificación de los datos de acceso al sistema por parte de los usuarios. |
| RNF07  | Validación de datos                      | El sistema debe estar en la capacidad de validar e indicar la obligatoriedad de los campos a llenar en los formularios; así como el tipo de caracteres admitidos y archivos compatibles. |
| RNF08  | Fiabilidad de datos                      | El sistema debe estar en la capacidad de actualizar los datos en la base de datos sin tener una pérdida de datos. |
| RNF09  | Documentación                            | Documentación detallada y comprensiva sobre el uso del sistema por medio de manuales de usuario. |
| RNF10  | Atajos de teclado                        | El sistema debe contener atajos por teclado para realizar ciertas acciones sencillas o de usabilidad. |
| RNF11  | Ingreso por primera vez a la plataforma  | Cuando el usuario ingresa por primera vez al aplicativo su usuario y contraseña es su número de identificación. Al ingresar, el sistema debe mostrar un formulario de cambio de contraseña que no puede ser omitido. |
| RNF12  | Soporte                                  | El sistema debe contar con un apartado de ayudas por si el usuario desconoce cómo realizar alguna acción, y que en este apartado se muestren soluciones a los posibles inconvenientes que se pueden presentar en el sistema. |
| RNF13  | Gestión centralizada de notificaciones   | El sistema debe contar con un módulo de notificaciones centralizado que gestione todas las notificaciones internas y externas (correos electrónicos). Debe ser capaz de registrar cada notificación generada, incluyendo detalles como el tipo de evento que la desencadena, la fecha y hora de envío, el estado (enviado, error, pendiente) y el destinatario. |
| RNF14  | Personalización de notificaciones        | El módulo debe permitir la personalización de los mensajes de notificación, de manera que se adapten al evento específico, incluyendo nombre del usuario, tipo de acción realizada y fecha del evento. |

# Aspectos que No Incluye la Solución

- La aplicación no funcionará en entorno de escritorio.
- No se realizarán las bitácoras dentro del sistema.
- No se realizará el proceso de certificaciones.

---

# Tecnologías y Herramientas - Aplicación Servidor

| Categoría                        | Herramientas / Tecnologías           |
|----------------------------------|--------------------------------------|
| Lenguajes de Programación        | JavaScript, HTML, CSS                |
| Frameworks                       | React                                |
| Base de Datos                    | MySQL                                |
| Plataforma                       | Web                                  |
| Entorno de Desarrollo (IDE)      | Visual Studio Code                   |

---

# Tecnologías y Herramientas - Aplicación Móvil Android

**Nota:** Aún no se han definido específicamente. Se recomienda incluir:

- Lenguajes de programación (ej. Kotlin, Java, Dart)
- Base de datos local (ej. SQLite, Room, Hive)
- IDE (ej. Android Studio)
- Frameworks (opcional: React Native, Flutter)

---

# Requerimientos de Infraestructura

| Recurso       | Especificación         |
|---------------|------------------------|
| Servidor      | PowerEdge R7525        |

---

# Requerimientos de Seguridad

- Acceso mediante login.
- Encriptación de la información en la base de datos.
- Realizar copias de seguridad frecuentemente.
- Control de acceso y permisos por usuario.
- Garantizar protocolos de protección de datos para evitar modificaciones no autorizadas.

---

# Plan de Trabajo del Proyecto

| Etapa         | Actividad Principal / Secundaria                                                                 | Fecha Inicio | Fecha Fin   | Responsables                                                                 | Recursos                                   |
|---------------|--------------------------------------------------------------------------------------------------|--------------|-------------|------------------------------------------------------------------------------|--------------------------------------------|
| Requerimientos| Diseñar instrumentos, entrevistas, informe de requerimientos, mapa y ficha de procesos           | 10/04/2023   | 15/12/2023  | Johan, Julián, Samuel, Gian Franco                                          | Computadores, Office, IDE, hojas           |
| Análisis      | Modelado de UML, informes, diagramas de flujo, pseudocódigo, arquitectura de diseño              | 10/04/2023   | 05/04/2024  | Johan, Julián, Samuel, Gian Franco                                          | Computadores, Office, herramientas UML     |
| Diseño        | Prototipos, mockups, diagramas de componentes y aplicaciones distribuidas                        | 04/2024      | 06/2024     | Johan, Julián, Samuel, Gian Franco                                          | Computadores, Office, IDE                  |
| Desarrollo    | Construcción del sistema de información y base de datos                                          | 11/2024      | 07/2025     | Johan, Julián, Samuel, Gian Franco                                          | Computadores, Office, IDE                  |
| Pruebas       | Pruebas funcionales y de integración                                                             | 11/2024      | 07/2025     | Johan, Julián, Samuel, Gian Franco                                          | Computadores, herramientas de testing      |
| Implantación  | Montaje en el servidor, entrega de documentación y manuales de usuario                          | 04/2025      | 07/2025     | Johan, Julián, Samuel, Gian Franco                                          | Computadores, Office, documentación        |

---

# Equipo de Trabajo

| Nombre                         | Rol      | Entidad | Disponibilidad |
|--------------------------------|----------|---------|----------------|
| Johan Andrey Palencia Ramirez | Aprendiz | SENA    | Tiempo completo |
| Julian David Guzman Hurtado   | Aprendiz | SENA    | Tiempo completo |
| Gian Franco Londoño           | Aprendiz | SENA    | Tiempo completo |
| Samuel Jaramillo Ramirez      | Aprendiz | SENA    | Tiempo completo |

---

# Riesgos del Proyecto

| Riesgo                                      | Descripción                                                                                                  | Probabilidad | Impacto | Acción Correctiva                                                                                         | Responsable                           |
|---------------------------------------------|--------------------------------------------------------------------------------------------------------------|--------------|---------|-------------------------------------------------------------------------------------------------------------|----------------------------------------|
| Retraso en desarrollo                       | Problemas personales o demoras en entregas.                                                                  | Media        | Alta    | Pausar el desarrollo hasta resolver inconvenientes.                                                        | Todo el equipo                         |
| Retraso en transcripción                    | Transcripción de entrevista más lenta de lo esperado.                                                        | Media        | Alta    | Distribuir la tarea entre varios integrantes.                                                              | Todo el equipo                         |
| Falta de segunda entrevista                 | No se realiza una segunda reunión para validar requerimientos.                                               | Media        | Alta    | Solicitar activamente una segunda entrevista al cliente.                                                  | Todo el equipo                         |
| Falta de documentación                      | Partes del sistema no están documentadas o la documentación es incompleta.                                   | Alta         | Alta    | Asignar responsable claro para completar toda la documentación.                                            | Todo el equipo                         |
| Abandono de un miembro                      | Un integrante deja el proyecto por razones personales o profesionales.                                       | Media        | Alta    | Compartir avances diariamente. Redistribuir actividades si un miembro se retira.                          | Todo el equipo                         |
| Cambios de requerimientos por parte cliente | Cliente desea modificar funcionalidades después del desarrollo.                                              | Alta         | Alta    | Acordar un alcance claro al inicio del proyecto y registrarlo por escrito.                                | Todo el equipo                         |

---













