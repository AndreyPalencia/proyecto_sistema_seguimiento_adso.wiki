# Requerimientos Funcionales y Requerimientos No Funcionales

## DESCRIPCIÓN GENERAL DEL REQUERIMIENTO

Los usuarios del sistema tendrán la capacidad de realizar las diferentes acciones de crear, visualizar, modificar, eliminar, listar, buscar, generar reportes y demás acciones descritas más adelante sobre las bitácoras, los usuarios, agendamientos de visitas, observaciones, seguimiento a las bitácoras y documentos subidos al sistema; dependiendo del rol que ocupen en el sistema.

---

## REQUERIMIENTOS FUNCIONALES

### TABLA DE CARACTERIZACIÓN - ACTORES DEL SISTEMA

| **ID**     | **NOMBRES**                   |
|------------|-------------------------------|
| SU_ADMIN   | Super Administrador           |
| APR        | Aprendiz                      |
| INSDS      | Instructor de seguimiento     |

---

### REQUERIMIENTOS FUNCIONALES RF – Actor `SU_ADMIN`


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








