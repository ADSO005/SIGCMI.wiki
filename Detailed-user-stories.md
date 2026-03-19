# UH-01 Patient Registration

| HU001 | Registro, Autenticación y Recuperación de Contraseña | Responsable |
|------|-------------------------------------------------------|-------------|
| Elemento | Historia de Usuario: Como paciente quiero registrarme en el sistema para acceder a los servicios de la plataforma. | Product Owner |
| Usuario | Paciente | Analista de Requerimientos |
| Criterios de Aceptación | El sistema debe permitir registrar datos personales, validar correo, crear contraseña y permitir recuperación de contraseña. | QA / Tester |
| Prototipo | Formulario con campos: nombres, apellidos , celular, fecha de nacimiento, ciudad, departamento, tipo de documento, documento, correo, contraseña, confirmar contraseña y botón de registro. | Diseñador UX/UI |
| Notas Técnicas | Validación de datos, almacenamiento en base de datos, cifrado de contraseñas y recuperación mediante correo electrónico. | Desarrollador Backend |
| Criterio | La historia debe cumplir con el modelo INVEST. | Product Owner |
| Independiente | Puede desarrollarse sin depender de otras historias de usuario. | Equipo Scrum |
| Negociable | Los campos o método de registro pueden ajustarse según necesidades del cliente. | Product Owner |
| Valiosa | Permite a los pacientes crear una cuenta y acceder al sistema. | Cliente / Usuario |
| Estimable | Se puede estimar el esfuerzo de desarrollo por el equipo. | Scrum Master |
| Pequeña | La funcionalidad está limitada al registro y autenticación del paciente. | Equipo de Desarrollo |
| Comprobable | Se puede verificar mediante pruebas de registro, inicio de sesión y recuperación de contraseña. | QA / Tester |
| Mockup |  |
| Autor |  |

<br><br><br><br><br><br><br><br><br>

# UH-02 Physician Registration

| HU002 | Registro de Médico por Administrador | Responsable |
|------|---------------------------------------|-------------|
| Elemento | Historia de Usuario: Como administrador quiero registrar médicos en el sistema para que puedan acceder y gestionar sus pacientes. | Product Owner |
| Usuario | Administrador del sistema | Analista de Requerimientos |
| Criterios de Aceptación | El sistema debe permitir al administrador registrar nombres, apellidos, especialidad, número de licencia, ciudad, departamento, correo del médico y generar o asignar una contraseña. El sistema debe validar que la licencia y correo no estén registrados. | QA / Tester |
| Prototipo | Formulario con campos: registrar nombres, apellidos, especialidad, número de licencia, ciudad, departamento, correo del médico y generar o asignar una contraseña. | Diseñador UX/UI |
| Notas Técnicas | Validación de licencia, almacenamiento seguro, generación automática de contraseña o envío al correo del médico, permisos especiales solo para administradores. | Desarrollador Backend |
| Criterio | La historia debe cumplir con el modelo INVEST. | Product Owner |
| Independiente | Puede desarrollarse sin depender de otras funcionalidades. | Equipo Scrum |
| Negociable | Se puede modificar la información requerida para el registro según necesidades del sistema. | Product Owner |
| Valiosa | Permite al administrador gestionar el personal médico del sistema. | Paciente |
| Estimable | El equipo puede estimar el esfuerzo de desarrollo. | Scrum Master |
| Pequeña | La funcionalidad se limita al registro de médicos por parte del administrador. | Equipo de Desarrollo |
| Comprobable | Se valida mediante pruebas en las que un administrador registra a un médico y el médico puede iniciar sesión. | QA / Tester |
| Mockup |  |
| Autor |  |

<br><br><br><br><br><br><br><br><br>


# UH-03 Secure Login
| HU003 | Inicio de Sesión Seguro | Responsable |
|------|-------------------------|-------------|
| Elemento | Historia de Usuario: Como usuario del sistema quiero iniciar sesión de forma segura para acceder a mi cuenta y utilizar las funcionalidades de la plataforma. | Product Owner |
| Usuario | Administrador / Médico / Paciente | Analista de Requerimientos |
| Criterios de Aceptación | El sistema debe permitir ingresar correo y contraseña. El sistema debe validar las credenciales antes de permitir el acceso. Si los datos son incorrectos, debe mostrar un mensaje de error. | QA / Tester |
| Prototipo | Formulario con campos: correo electrónico, contraseña y botón **Iniciar Sesión**. También opción de **recuperar contraseña**. | Diseñador UX/UI |
| Notas Técnicas | Implementar autenticación segura, cifrado de contraseñas, validación de credenciales en base de datos y control de acceso según el tipo de usuario. | Desarrollador Backend |
| Criterio | La historia debe cumplir con el modelo INVEST. | Product Owner |
| Independiente | Puede desarrollarse sin depender de otras historias de usuario. | Equipo Scrum |
| Negociable | El método de autenticación puede modificarse según las necesidades del sistema. | Product Owner |
| Valiosa | Permite a los usuarios acceder al sistema de forma segura. | Cliente / Usuario |
| Estimable | El equipo puede estimar el tiempo necesario para su desarrollo. | Scrum Master |
| Pequeña | La funcionalidad se limita al proceso de autenticación del usuario. | Equipo de Desarrollo |
| Comprobable | Se puede verificar mediante pruebas de inicio de sesión correcto e incorrecto. | QA / Tester |
| Mockup||
| Autor||

<br><br><br><br><br><br><br><br><br>

# UH-04 Availability Management

| HU004 | Gestión de Disponibilidad de Médicos | Responsable |
|------|---------------------------------------|-------------|
| Elemento | Historia de Usuario: Como médico quiero gestionar mi disponibilidad en el sistema para que los pacientes puedan agendar citas en los horarios disponibles. | Product Owner |
| Usuario | Médico | Analista de Requerimientos |
| Criterios de Aceptación | El sistema debe permitir al médico agregar, modificar y eliminar horarios disponibles. El sistema debe mostrar esos horarios para que puedan ser usados en la programación de citas. | QA / Tester |
| Prototipo | Panel donde el médico pueda seleccionar días, horas disponibles y guardar su disponibilidad en el sistema. | Diseñador UX/UI |
| Notas Técnicas | Implementar módulo de calendario, almacenamiento de horarios en base de datos y validación para evitar horarios duplicados. | Desarrollador Backend |
| Criterio | La historia debe cumplir con el modelo INVEST. | Product Owner |
| Independiente | Puede desarrollarse sin depender de otras historias de usuario. | Equipo Scrum |
| Negociable | Los métodos de gestión de horarios pueden ajustarse según necesidades del sistema. | Product Owner |
| Valiosa | Permite organizar los horarios de los médicos y facilitar la programación de citas. | Paciente |
| Estimable | El equipo puede estimar el esfuerzo de desarrollo. | Scrum Master |
| Pequeña | La funcionalidad se limita a la gestión de horarios disponibles del médico. | Equipo de Desarrollo |
| Comprobable | Se puede verificar agregando, modificando y eliminando horarios disponibles en el sistema. | QA / Tester |
| Mockup||
| Autor||

<br><br><br><br><br><br><br><br><br>

# UH-05 Schedule Appointment

| HU005 | Agendar Cita Médica | Responsable |
|------|---------------------|-------------|
| Elemento | Historia de Usuario: Como paciente quiero agendar una cita médica con un doctor disponible para recibir atención médica en una fecha y hora específica. | Product Owner |
| Usuario | Paciente | Analista de Requerimientos |
| Criterios de Aceptación | El sistema debe permitir al paciente seleccionar un médico, ver los horarios disponibles y confirmar la cita médica. El sistema debe registrar la cita en la base de datos. | QA / Tester |
| Prototipo | Interfaz donde el paciente pueda seleccionar médico, fecha, hora disponible y confirmar la cita mediante un botón **Agendar Cita**. | Diseñador UX/UI |
| Notas Técnicas | Implementar calendario de citas, conexión con la disponibilidad del médico y almacenamiento de citas en la base de datos. | Desarrollador Backend |
| Criterio | La historia debe cumplir con el modelo INVEST. | Product Owner |
| Independiente | Puede desarrollarse sin depender de otras historias de usuario. | Equipo Scrum |
| Negociable | El proceso de agendamiento puede ajustarse según necesidades del sistema. | Product Owner |
| Valiosa | Permite a los pacientes reservar citas médicas de manera organizada. | Cliente / Usuario |
| Estimable | El equipo puede estimar el esfuerzo necesario para su desarrollo. | Scrum Master |
| Pequeña | La funcionalidad se limita al proceso de agendamiento de citas médicas. | Equipo de Desarrollo |
| Comprobable | Se puede verificar realizando pruebas donde un paciente agenda una cita correctamente en el sistema. | QA / Tester |
| Mockup||
| Autor||

<br><br><br><br><br><br><br><br><br>

# UH-06 Cancel Appointment

| HU006 | Cancelar Cita Médica | Responsable |
|------|----------------------|-------------|
| Elemento | Historia de Usuario: Como paciente quiero cancelar una cita médica programada para liberar el horario en caso de que no pueda asistir. | Product Owner |
| Usuario | Paciente | Analista de Requerimientos |
| Criterios de Aceptación | El sistema debe permitir al paciente visualizar sus citas programadas y cancelar una cita antes de la fecha establecida. El sistema debe actualizar la disponibilidad del médico. La cita solo se puede cancelar 6 horas antes de la cita , pasado ese tiempo no se puede reprogamar| QA / Tester |
| Prototipo | Interfaz donde el paciente pueda ver sus citas programadas y seleccionar la opción **Cancelar Cita**. | Diseñador UX/UI |
| Notas Técnicas | Actualizar la base de datos al cancelar la cita y liberar el horario correspondiente del médico en el sistema. | Desarrollador Backend |
| Criterio | La historia debe cumplir con el modelo INVEST. | Product Owner |
| Independiente | Puede desarrollarse sin depender de otras funcionalidades del sistema. | Equipo Scrum |
| Negociable | Las reglas de cancelación pueden cambiar según las políticas del sistema. | Product Owner |
| Valiosa | Permite al paciente gestionar sus citas y liberar espacios disponibles. | Cliente / Usuario |
| Estimable | El equipo puede estimar el esfuerzo necesario para su desarrollo. | Scrum Master |
| Pequeña | La funcionalidad se limita a cancelar citas programadas en el sistema. | Equipo de Desarrollo |
| Comprobable | Se puede verificar mediante pruebas donde un paciente cancela una cita y el sistema actualiza la disponibilidad. | QA / Tester |
| Mockup||
| Autor||

<br><br><br><br><br><br><br><br><br>

# UH-07 Reschedule Appointment

| HU007 | Reprogramar Cita Médica | Responsable |
|------|--------------------------|-------------|
| Elemento | Historia de Usuario: Como paciente quiero reprogramar una cita médica para cambiar la fecha u hora cuando no pueda asistir en el horario inicialmente agendado. | Product Owner |
| Usuario | Paciente | Analista de Requerimientos |
| Criterios de Aceptación | El sistema debe permitir al paciente seleccionar una cita existente y elegir una nueva fecha u hora disponible del médico. El sistema debe actualizar la cita en la base de datos. La cita solo se puede reprogramar 6 horas antes de la cita pasado ese tiempo no se puede reprogamar.| QA / Tester |
| Prototipo | Interfaz donde el paciente pueda ver sus citas programadas, seleccionar una cita y elegir una nueva fecha y hora disponible. | Diseñador UX/UI |
| Notas Técnicas | Actualizar la base de datos al cambiar la cita, verificar disponibilidad del médico y evitar conflictos de horario. | Desarrollador Backend |
| Criterio | La historia debe cumplir con el modelo INVEST. | Product Owner |
| Independiente | Puede desarrollarse sin depender de otras funcionalidades del sistema. | Equipo Scrum |
| Negociable | Las reglas de reprogramación pueden ajustarse según las políticas del sistema. | Product Owner |
| Valiosa | Permite a los pacientes cambiar sus citas sin tener que cancelarlas y crear una nueva. | Cliente / Usuario |
| Estimable | El equipo puede estimar el esfuerzo necesario para su desarrollo. | Scrum Master |
| Pequeña | La funcionalidad se limita al cambio de fecha u hora de una cita existente. | Equipo de Desarrollo |
| Comprobable | Se puede verificar mediante pruebas donde un paciente reprograma una cita y el sistema actualiza el horario correctamente. | QA / Tester |
| Mockup||
| Autor||

<br><br><br><br><br><br><br><br><br>

# UH-08 Reminder Notification

| HU008 | Notificación de Recordatorio de Cita | Responsable |
|------|---------------------------------------|-------------|
| Elemento | Historia de Usuario: Como paciente quiero recibir un recordatorio de mi cita médica para no olvidar la fecha y hora programada. | Product Owner |
| Usuario | Paciente | Analista de Requerimientos |
| Criterios de Aceptación | El sistema debe enviar una notificación o recordatorio al paciente antes de la cita médica, 24 horas antes, mediante correo electrónico y mensaje de  Whatsapp. | QA / Tester |
| Prototipo | Sistema de notificaciones que envía un mensaje recordando la fecha, hora y médico de la cita programada. | Diseñador UX/UI |
| Notas Técnicas | Implementar servicio de notificaciones automáticas, programación de envío antes de la cita y conexión con la base de datos de citas. | Desarrollador Backend |
| Criterio | La historia debe cumplir con el modelo INVEST. | Product Owner |
| Independiente | Puede desarrollarse sin depender de otras funcionalidades del sistema. | Equipo Scrum |
| Negociable | El medio de notificación puede cambiar según las necesidades del sistema (correo, SMS o notificación interna). | Product Owner |
| Valiosa | Ayuda a los pacientes a recordar sus citas médicas y reduce ausencias. | Cliente / Usuario |
| Estimable | El equipo puede estimar el esfuerzo necesario para su desarrollo. | Scrum Master |
| Pequeña | La funcionalidad se limita al envío de recordatorios de citas. | Equipo de Desarrollo |
| Comprobable | Se puede verificar mediante pruebas donde el sistema envía un recordatorio antes de la cita programada. | QA / Tester |
| Mockup||
| Autor||

<br><br><br><br><br><br><br><br><br>

# UH-09 Medical History

| HU009 | Gestión de Historial Médico | Responsable |
|------|------------------------------|-------------|
| Elemento | Historia de Usuario: Como médico quiero registrar y consultar el historial médico de los pacientes para tener información sobre diagnósticos, tratamientos y consultas anteriores. | Product Owner |
| Usuario | Médico | Analista de Requerimientos |
| Criterios de Aceptación | El sistema debe permitir al médico registrar diagnósticos, tratamientos y observaciones en el historial médico del paciente. El sistema debe permitir consultar el historial cuando sea necesario. | QA / Tester |
| Prototipo | Interfaz donde el médico pueda ver la información del paciente y agregar nuevos registros al historial médico. | Diseñador UX/UI |
| Notas Técnicas | Implementar base de datos para almacenar historiales médicos, relación entre pacientes y médicos y control de acceso a la información. | Desarrollador Backend |
| Criterio | La historia debe cumplir con el modelo INVEST. | Product Owner |
| Independiente | Puede desarrollarse sin depender de otras funcionalidades del sistema. | Equipo Scrum |
| Negociable | Los campos del historial médico pueden modificarse según los requerimientos del sistema. | Product Owner |
| Valiosa | Permite llevar un registro completo de la información médica de los pacientes. | Cliente / Usuario |
| Estimable | El equipo puede estimar el esfuerzo necesario para su desarrollo. | Scrum Master |
| Pequeña | La funcionalidad se limita a la gestión del historial médico de los pacientes. | Equipo de Desarrollo |
| Comprobable | Se puede verificar mediante pruebas donde el médico registra y consulta información del historial médico. | QA / Tester |
| Mockup||
| Autor||

<br><br><br><br><br><br><br><br><br>

# UH-10 Administrative Panel

<br><br><br><br><br><br><br><br><br>

# UH-11 Specialty Management

<br><br><br><br><br><br><br><br><br>
