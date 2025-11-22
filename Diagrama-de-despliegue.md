#  Diagrama de Despliegue

<img width="717" height="686" alt="Diagrama de despliegue" src="https://github.com/user-attachments/assets/bde0c73e-3de7-40d0-941e-2cb354ebc2e6" />


***


A continuación, se presenta la arquitectura de despliegue del sistema Agenda Médica Personal "MedPlanner", una solución móvil diseñada para facilitar la gestión integral de citas médicas, medicamentos y recordatorios automatizados.

***

## 1. Dispositivo del Usuario: Aplicación Móvil Android

El acceso principal al sistema se realiza desde la aplicación móvil desarrollada en Flutter (Dart) y distribuida como APK para dispositivos Android.
La aplicación aprovecha las APIs del SDK Android 35–36.

Desde este entorno, el usuario puede:

* Iniciar sesión y registrarse
* Crear, modificar y cancelar citas médicas
* Programar recordatorios de citas y medicamentos
* Visualizar historial médico
* Recibir notificaciones de recordatorios o confirmaciones

Cada interacción se comunica con el backend mediante solicitudes HTTPS, protegiendo la información sensible del paciente.

## 2. Servidor que aloja el servicio Backend

El núcleo de la aplicación reside en un servidor donde se ejecuta el backend desarrollado con Quarkus sobre Java 17.
Este módulo es responsable de todo el procesamiento de información y lógica del negocio. Dentro de él se gestionan:

1. Servicios de la agenda médica:

* Gestión de citas médicas
* Gestión de medicamentos
* Seguimiento de historial médico
* Visualización de citas asistidas, canceladas o pendientes
* Visualización de medicamentos consumidos, no consumidos o pendientes

2. Servicios adicionales:

* Envío de notificaciones automatizadas
* Validación de autenticaciones a través de JWT
* Configuración de recordatorios

El backend está preparado para ejecutarse en un entorno local con posibilidad a ejecutarse en plataformas externas como Render e incluso en contenedores Docker para despliegues escalables.

## 3. Base de Datos: PostgreSQL 

La plataforma utiliza PostgreSQL como motor de base de datos, encargado de almacenar:

* Información de usuarios
* Registros de citas
* Registros de medicamentos
* Historial médico del paciente
* Configuraciones de recordatorios

## 4. Servicio Externo de Correo: Gmail SMTP

Para funciones relacionadas con Recuperación de contraseña

El backend se integra con Gmail SMTP a través de los puertos seguros 465/587.
Este servicio permite que el usuario reciba notificaciones clave sin depender de la app abierta.

## 5. Seguridad: Tokens JWT firmados con OpenSSL

El sistema emplea tokens JWT para autenticar cada acción del usuario.
Estas credenciales están firmadas mediante claves generadas con OpenSSL, lo que permite:

* Sesiones seguras
* Validaciones rápidas
* Prevención de accesos no autorizados