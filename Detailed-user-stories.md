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
---
# UH-02 Physician Registration

| HU002 | Registro de Médico por Administrador | Responsable |
|------|---------------------------------------|-------------|
| Elemento | Historia de Usuario: Como administrador quiero registrar médicos en el sistema para que puedan acceder y gestionar sus pacientes. | Product Owner |
| Usuario | Administrador del sistema | Analista de Requerimientos |
| Criterios de Aceptación | El sistema debe permitir al administrador registrar nombres, apellidos, especialidad, número de licencia, ciudad, departamento, correo del médico y generar o asignar una contraseña. El sistema debe validar que la licencia y correo no estén registrados. | QA / Tester |
| Prototipo | Formulario con campos: egistrar nombres, apellidos, especialidad, número de licencia, ciudad, departamento, correo del médico y generar o asignar una contraseña. | Diseñador UX/UI |
| Notas Técnicas | Validación de licencia, almacenamiento seguro, generación automática de contraseña o envío al correo del médico, permisos especiales solo para administradores. | Desarrollador Backend |
| Criterio | La historia debe cumplir con el modelo INVEST. | Product Owner |
| Independiente | Puede desarrollarse sin depender de otras funcionalidades. | Equipo Scrum |
| Negociable | Se puede modificar la información requerida para el registro según necesidades del sistema. | Product Owner |
| Valiosa | Permite al administrador gestionar el personal médico del sistema. | Paciente |
| Estimable | El equipo puede estimar el esfuerzo de desarrollo. | Scrum Master |
| Pequeña | La funcionalidad se limita al registro de médicos por parte del administrador. | Equipo de Desarrollo |
| Comprobable | Se valida mediante pruebas en las que un administrador registra a un médico y el médico puede iniciar sesión. | QA / Tester |
---
# UH-03 Secure Login
---
# UH-04 Availability Management
---
# UH-05 Schedule Appointment
---
# UH-06 Cancel Appointment
---
# UH-07 Reschedule Appointment
---
# UH-08 Reminder Notification
---
# UH-09 Medical History
---
# UH-10 Administrative Panel
---
# UH-11 Specialty Management
---