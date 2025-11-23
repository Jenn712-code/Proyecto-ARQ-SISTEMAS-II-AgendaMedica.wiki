##  Daily N°11 - Sprint 3/4

###  Fecha: 18 / Noviembre / 2025 - Hora: 10:00am
***

* Asistente: Product Owner / Desarrollador: Deisy Jiménez 
* Asistente: Scrum Master / Desarrollador: Jennifer López

Se trabaja en algunas HU correspondientes al Sprint 4 para dar finalidad y cierre al proyecto

| HU Asignadas                                              | Desarrollador| ¿Qué ha hecho?  | ¿Hay bloqueantes? | ¿Qué voy a hacer?            |
|-----------------------------------------------------------|--------------|-----------------|-------------------|------------------------------|
| [HU014](HU014) Registro de nuevo usuario                  | Jennifer     | Se crean los servicios, repositorio, dto y recursos para la creación y registro del paciente a la app, se conecta con el frontend, se hacen validaciones y el paciente se registra correctamente      | No| HU TERMINADA|

##  Daily N°10 - Sprint 3/4

###  Fecha: 15 / Noviembre / 2025 - Hora: 04:20pm
***

* Asistente: Product Owner / Desarrollador: Deisy Jiménez 
* Asistente: Scrum Master / Desarrollador: Jennifer López

### Deuda técnica
| HU Asignadas                                              | Desarrollador| ¿Qué ha hecho?  | ¿Hay bloqueantes? | ¿Qué voy a hacer?            |
|-----------------------------------------------------------|--------------|-----------------|-------------------|------------------------------|
| [HU012](HU012) Registrar archivo en historial médico|  Deisy|No se lográ la conexión con el backend para la carga de archivos pdf |Si   | Tratar de solucionar el error |


##  Daily N°9 - Sprint 3/4

###  Fecha: 13 / Noviembre / 2025 - Hora: 09:15am
***

* Asistente: Product Owner / Desarrollador: Deisy Jiménez 
* Asistente: Scrum Master / Desarrollador: Jennifer López

### Deuda técnica
| HU Asignadas                                              | Desarrollador| ¿Qué ha hecho?  | ¿Hay bloqueantes? | ¿Qué voy a hacer?            |
|-----------------------------------------------------------|--------------|-----------------|-------------------|------------------------------|
| [HU006](HU006) Recibir notificación de citas médicas |  Deisy       |Se realizan pruebas de notificaciones push genéricas sin conexión al backend generadas a través de pulsar un botón para comprobar su funcionamiento y es satisfactorio| No| Intentar seguir la misma metodología con conexión a backend para probar su funcionamiento|
| [HU008](HU008) Recibir notificación de medicamentos |  Jennifer       |Se realizan pruebas de notificaciones push genéricas sin conexión al backend generadas a través de pulsar un botón para comprobar su funcionamiento y es satisfactorio |No   |Intentar seguir la misma metodología con conexión a backend para probar su funcionamiento|

##  Daily N°8 - Sprint 3

###  Fecha: 11 / Noviembre / 2025 - Hora: 04:20pm
***

* Asistente: Product Owner / Desarrollador: Deisy Jiménez 
* Asistente: Scrum Master / Desarrollador: Jennifer López

| HU Asignadas                                              | Desarrollador| ¿Qué ha hecho?  | ¿Hay bloqueantes? | ¿Qué voy a hacer?            |
|-----------------------------------------------------------|--------------|-----------------|-------------------|------------------------------|
| [HU012](HU012) Registrar archivo en historial médico|  Deisy|Se completó el diseño de la pantalla de Historial Médico, junto con la implementación del flujo de carga de archivos en el frontend. Actualmente, el usuario puede seleccionar y visualizar los archivos cargados en la interfaz |No   | Conectar el frontend con el backend para el guardado de archivos en formato PDF y habilitar la carga automática de estos una vez almacenados en el servidor |
| [HU016](HU016) Visualizar citas pendientes|  Deisy       |Se implementó el envío de un JSON desde el backend con la categoría “citas pendientes”, permitiendo al frontend cargar dinámicamente las citas tanto desde la base de datos como desde las creadas recientemente. La vista correspondiente en el TabBar se actualiza en tiempo real |No   | HU TERMINADA|
| [HU017](HU017) Visualizar citas asistidas|  Deisy       |Se implementó el envío de un JSON desde el backend con la categoría “citas asistidas”, permitiendo al frontend cargar dinámicamente las citas tanto desde la base de datos como desde las creadas recientemente. La vista correspondiente en el TabBar se actualiza en tiempo real |No   | HU TERMINADA|
| [HU018](HU018) Visualizar citas canceladas|  Deisy       |Se implementó el envío de un JSON desde el backend con la categoría “citas no asistidas”, permitiendo al frontend cargar dinámicamente las citas tanto desde la base de datos como desde las creadas recientemente. La vista correspondiente en el TabBar se actualiza en tiempo real |No   | HU TERMINADA|
| [HU019](HU019) Visualizar medicamentos programados|  Jennifer    |Se implementó el envío de un JSON desde el backend con la categoría “medicamentos programados”, permitiendo al frontend cargar dinámicamente los medicamentos tanto desde la base de datos como desde los creados recientemente. La vista correspondiente en el TabBar se actualiza en tiempo real|No|HU TERMINADA|
| [HU020](HU020) Visualizar medicamentos consumidos|  Jennifer    |Se implementó el envío de un JSON desde el backend con la categoría “medicamentos consumidos”, permitiendo al frontend cargar dinámicamente los medicamentos tanto desde la base de datos como desde los creados recientemente. La vista correspondiente en el TabBar se actualiza en tiempo real|No|HU TERMINADA|
| [HU021](HU021) Visualizar medicamentos omitidos|  Jennifer    |Se implementó el envío de un JSON desde el backend con la categoría “medicamentos no consumidos”, permitiendo al frontend cargar dinámicamente los medicamentos tanto desde la base de datos como desde los creados recientemente. La vista correspondiente en el TabBar se actualiza en tiempo real|No|HU TERMINADA|

##  Daily N°7 - Sprint 3

###  Fecha: 09 / Noviembre / 2025 - Hora: 10:51pm
***

* Asistente: Product Owner / Desarrollador: Deisy Jiménez 
* Asistente: Scrum Master / Desarrollador: Jennifer López

### Deuda técnica
| HU Asignadas                                              | Desarrollador| ¿Qué ha hecho?  | ¿Hay bloqueantes? | ¿Qué voy a hacer?            |
|-----------------------------------------------------------|--------------|-----------------|-------------------|------------------------------|
| [HU006](HU006) Recibir notificación de citas médicas |  Deisy       |Se implementaron los plugins necesarios para la configuración de notificaciones locales en Android; sin embargo, al realizar las pruebas no se generaron correctamente las notificaciones push| Si| Intentar solucionar el inconveniente con la generación de notificaciones push; en caso de no lograrlo, continuar con el desarrollo de las demás HUs asignadas|
| [HU008](HU008) Recibir notificación de medicamentos |  Jennifer       |Se implementaron los plugins y los archivos.dart necesarios para la configuración de notificaciones locales en Android; sin embargo, al realizar las pruebas no se generaron correctamente las notificaciones push |Si   |Intentar solucionar el inconveniente con la generación de notificaciones push; en caso de no lograrlo, continuar con el desarrollo de las demás HUs asignadas |

##  Daily N°6 - Sprint 3

###  Fecha: 07 / Noviembre / 2025 - Hora: 10:51pm
***

* Asistente: Product Owner / Desarrollador: Deisy Jiménez 
* Asistente: Scrum Master / Desarrollador: Jennifer López

### Deuda técnica
| HU Asignadas                                              | Desarrollador| ¿Qué ha hecho?  | ¿Hay bloqueantes? | ¿Qué voy a hacer?            |
|-----------------------------------------------------------|--------------|-----------------|-------------------|------------------------------|
| [HU006](HU006) Recibir notificación de citas médicas      |  Deisy       |Se mejoró el servicio de notificaciones para evitar que, al modificar la configuración del tiempo de anticipación del recordatorio, todas las notificaciones previamente generadas se actualicen con el nuevo valor. Ahora, si el tiempo de anticipación ya corresponde a una fecha pasada respecto al día actual, la notificación no se modifica; en cambio, si está dentro del rango válido, sí se actualiza correctamente, se comprueba en API Tester y la respuesta es satisfactoria| No| Implementar en el frontend los plugins y la lógica necesarios para recibir en el emulador de Android la notificación push correspondiente a la próxima cita médica |
| [HU008](HU008) Recibir notificación de medicamentos       |  Jennifer    |Se mejoró el servicio de notificaciones para evitar que, al modificar la configuración del tiempo de anticipación del recordatorio, todas las notificaciones previamente generadas se actualicen con el nuevo valor. Ahora, si el tiempo de anticipación ya corresponde a una fecha pasada respecto al día actual, la notificación no se modifica; en cambio, si está dentro del rango válido, sí se actualiza correctamente, se comprueba en API Tester y la respuesta es satisfactoria|No   |Implementar en el frontend los plugins y la lógica necesarios para recibir en el emulador de Android la notificación push correspondiente a la próxima cita médica |

##  Daily N°5 - Sprint 3

###  Fecha: 05 / Noviembre / 2025 - Hora: 10:51pm
***

* Asistente: Product Owner / Desarrollador: Deisy Jiménez 
* Asistente: Scrum Master / Desarrollador: Jennifer López

### Deuda técnica
| HU Asignadas                                              | Desarrollador| ¿Qué ha hecho?  | ¿Hay bloqueantes? | ¿Qué voy a hacer?            |
|-----------------------------------------------------------|--------------|-----------------|-------------------|------------------------------|
| [HU006](HU006) Recibir notificación de citas médicas |  Deisy       |Se completó la verificación de configuración de recordatorios  antes de guardar una cita. Si el usuario no tiene configurado el recordatorio, (debido a que con la configuración del recordatorio y la creacion de la cita, se generan automáticamente las notificaciones) se muestra un popup de confirmación (DialogUtils.showDialogConfirm) que redirige automáticamente al perfil para configurar el recordatorio. También se actualizó la función de guardado de cita para validar sesión, token y estado de configuración; si en el popup de configurar recordatorio de cita el usuario confirma o cancela, igualmente se le redirige a la página de crear cita con los campos previamente llenados| No| Integrar la lógica de envío de notificación en el backend una vez se confirme el registro exitoso de la cita   |
| [HU008](HU008) Recibir notificación de medicamentos |  Jennifer       |Se completó la verificación de configuración de recordatorios antes de guardar un medicamento. Si el usuario no tiene configurado el recordatorio, se muestra un popup de confirmación (DialogUtils.showDialogConfirm) que redirige automáticamente al perfil para configurar el recordatorio. También se actualizó la función de guardado de medicamento para validar sesión, token y estado de configuración; si en el popup de configurar recordatorio de medicamento el usuario confirma o cancela, igualmente se le redirige a la página de crear medicamento con los campos previamente llenados. Este flujo es importante para asegurar la correcta asignación de las notificaciones |No   | Integrar la lógica de envío de notificación en el backend una vez se confirme el registro exitoso del medicamento|

##  Daily N°4 - Sprint 3

###  Fecha: 03 / Noviembre / 2025 - Hora: 8:50pm
***

* Asistente: Product Owner / Desarrollador: Deisy Jiménez 
* Asistente: Scrum Master / Desarrollador: Jennifer López

### Deuda técnica
| HU Asignadas                                              | Desarrollador| ¿Qué ha hecho?  | ¿Hay bloqueantes? | ¿Qué voy a hacer?            |
|-----------------------------------------------------------|--------------|-----------------|-------------------|------------------------------|
| [HU006](HU006) Recibir notificación de citas médicas |  Deisy       |Se logró finalizar la implementación y el flujo correcto del servicio de generación de citas, el cual se ejecuta al guardar una cita validando la cédula del paciente y el tipo de servicio correspondiente |Manejo de errores cuando el recordatorio no ha sido asignado después de guardar la cita y activar el recordatorio| Solucionar el bloqueante e implementar el flujo de guardado de cita en el frontend con configuración de recordatorio cuando esta no exista, además del almacenamiento de notificaciones en la base de datos|
| [HU008](HU008) Recibir notificación de medicamentos |  Jennifer       |Se terminó de implementar en los servicios el cálculo del tiempo de anticipación de las notificaciones generadas a partir de la duración y la frecuencia del tratamiento. Adicionalmente, se limitaron dichos campos a una duración máxima de un mes y una frecuencia máxima de 24 horas |No   | Continuar con la implementación del flujo correspondiente en el frontend|


##  Daily N°3 - Sprint 3

###  Fecha: 01 / Noviembre / 2025 - Hora: 10:51pm
***

* Asistente: Product Owner / Desarrollador: Deisy Jiménez 
* Asistente: Scrum Master / Desarrollador: Jennifer López

### Deuda técnica
| HU Asignadas                                              | Desarrollador| ¿Qué ha hecho?  | ¿Hay bloqueantes? | ¿Qué voy a hacer?            |
|-----------------------------------------------------------|--------------|-----------------|-------------------|------------------------------|
| [HU006](HU006) Recibir notificación de citas médicas |  Deisy       |Se están creando los servicios correspondientes para la generación de notificaciones. Cuando el campo citRecordatorio (de tipo booleano) sea True, se generará la notificación asociada en BD |No   | Continuar con la implementación del backend para posteriormente configurar las notificaciones push en el frontend|
| [HU008](HU008) Recibir notificación de medicamentos |  Jennifer       |Se están desarrollando los servicios correspondientes para la generación de notificaciones. Cuando el campo medRecordatorio (de tipo booleano) sea True, se generarán las notificaciones asociadas según el valor del campo citDuracion en la base de datos, el cual determina la cantidad de notificaciones periódicas |No   | Continuar con la implementación del backend para posteriormente configurar las notificaciones push en el frontend|

##  Daily N°2 - Sprint 3

###  Fecha: 30 / Octubre / 2025 - Hora: 8:24pm
***

* Asistente: Product Owner / Desarrollador: Deisy Jiménez 
* Asistente: Scrum Master / Desarrollador: Jennifer López

| HU Asignadas                                              | Desarrollador| ¿Qué ha hecho?  | ¿Hay bloqueantes? | ¿Qué voy a hacer?            |
|-----------------------------------------------------------|--------------|-----------------|-------------------|------------------------------|
| [HU016](HU016) Visualizar citas pendientes|  Deisy       |Se creó la pantalla de Visualizar citas pendientes utilizando un Tab Bar para la navegación entre secciones y widgets tipo card para mostrar los atributos de cada cita de manera visual y ordenada |No   | Continuar con deuda técnica|
| [HU017](HU017) Visualizar citas asistidas|  Deisy       |Se desarrolló la pantalla de Visualizar citas asistidas aplicando un Tab Bar para la navegación y widgets tipo card para la presentación de los detalles de cada cita |No   | Continuar con deuda técnica|
| [HU018](HU018) Visualizar citas canceladas|  Deisy       |Se implementó la pantalla de Visualizar citas canceladas usando un Tab Bar para organizar la navegación entre categorías y widgets tipo card para mostrar la información de cada cita de forma clara y accesible |No   | Continuar con deuda técnica|
| [HU019](HU019) Visualizar medicamentos programados|  Jennifer    |Se creó la pantalla de Visualizar medicamentos programados utilizando un Tab Bar para navegar entre categorías de medicamentos y widgets tipo card para presentar los atributos de cada medicamento de manera organizada|No|Continuar con deuda técnica|
| [HU020](HU020) Visualizar medicamentos consumidos|  Jennifer    |Se desarrolló la pantalla de Visualizar medicamentos consumidos aplicando un Tab Bar para la navegación y widgets tipo card para mostrar los detalles de cada medicamento consumido de manera clara|No|Continuar con deuda técnica|
| [HU021](HU021) Visualizar medicamentos omitidos|  Jennifer    |Se implementó la pantalla de Visualizar medicamentos omitidos usando un Tab Bar para organizar la navegación entre secciones y widgets tipo card para mostrar la información de los medicamentos omitidos de forma estructurada|No|Continuar con deuda técnica|

### Deuda técnica
| HU Asignadas                                              | Desarrollador| ¿Qué ha hecho?  | ¿Hay bloqueantes? | ¿Qué voy a hacer?            |
|-----------------------------------------------------------|--------------|-----------------|-------------------|------------------------------|
| [HU005](HU005) - Configurar recordatorio de citas médicas | Deisy Jiménez   | Se logró conectar correctamente el backend con el frontend, permitiendo guardar en la base de datos la configuración del tiempo de anticipación para el recordatorio de citas médicas. Además, se muestra en el desplegable un trailing text que indica el tiempo configurado  | No | HU TERMINADA |
| [HU007](HU007) - Configurar recordatorio de medicamentos  | Jennifer López   | Se logró conectar correctamente el backend con el frontend, permitiendo guardar en la base de datos la configuración del tiempo de anticipación para el recordatorio de medicamentos. Además, se muestra en el desplegable un trailing text que indica el tiempo configurado | No | HU TERMINADA |

##  Daily N°1 - Sprint 3

###  Fecha: 28 / Octubre / 2025 - Hora: 7:00am
***

* Asistente: Product Owner / Desarrollador: Deisy Jiménez 
* Asistente: Scrum Master / Desarrollador: Jennifer López

| HU Asignadas                                              | Desarrollador| ¿Qué ha hecho?  | ¿Hay bloqueantes? | ¿Qué voy a hacer?            |
|-----------------------------------------------------------|--------------|-----------------|-------------------|------------------------------|
| [HU012](HU012) Registrar archivo en historial médico|  Jennifer    |Se diseño el mockup de la pantalla de Registrar archivo en historial médico |No   | Continuar con la implementación de la idea de diseño de pantallas en el Frontend |
| [HU016](HU016) Visualizar citas pendientes|  Deisy       |Se diseño el mockup de la pantalla de Visualizar citas pendientes |No   | Continuar con la implementación de la idea de diseño de pantallas en el Frontend|
| [HU017](HU017) Visualizar citas asistidas|  Deisy       |Se diseño el mockup de la pantalla de Visualizar citas asistidas |No   | Continuar con la implementación de la idea de diseño de pantallas en el Frontend|
| [HU018](HU018) Visualizar citas canceladas|  Deisy       |Se diseño el mockup de la pantalla de Visualizar citas canceladas |No   | Continuar con la implementación de la idea de diseño de pantallas en el Frontend|
| [HU019](HU019) Visualizar medicamentos programados|  Jennifer    |Se diseño el mockup de la pantalla de Visualizar medicamentos programados |No   | Continuar con la implementación de la idea de diseño de pantallas en el Frontend|
| [HU020](HU020) Visualizar medicamentos consumidos|  Jennifer    |Se diseño el mockup de la pantalla de Visualizar medicamentos consumidos |No   | Continuar con la implementación de la idea de diseño de pantallas en el Frontend|
| [HU021](HU021) Visualizar medicamentos omitidos|  Jennifer    |Se diseño el mockup de la pantalla de Visualizar medicamentos omitidos |No | Continuar con la implementación de la idea de diseño de pantallas en el Frontend|



