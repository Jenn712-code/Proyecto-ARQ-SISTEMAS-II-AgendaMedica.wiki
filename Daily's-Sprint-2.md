##  Daily N°8 - Sprint 2

###  Fecha: 26 / Octubre / 2025 - Hora: 8:00pm
***

* Asistente: Product Owner / Desarrollador: Deisy Jiménez 
* Asistente: Scrum Master / Desarrollador: Jennifer López

| HU Asignadas                                              | Desarrollador| ¿Qué ha hecho?  | ¿Hay bloqueantes? | ¿Qué voy a hacer?            |
|-----------------------------------------------------------|--------------|-----------------|-------------------|------------------------------|
| [HU005](HU005) - Configurar recordatorio de citas médicas | Deisy Jiménez   | Se corrigió la clase Recordatorio en el backend y se modificó la relación con la entidad de usuario a través de una asociación @ManyToOne. Esto permitió que las configuraciones quedaran correctamente vinculadas al usuario autenticado. Se realizaron pruebas de registro y recuperación de datos en la base de datos| Parcialmente. Aunque la relación ya se corrigió, fue necesario ajustar el tipo de servicio para que el token del usuario se reconociera correctamente al momento de guardar la configuración | Validar que la configuración de citas se almacene de forma independiente para cada usuario y no se mezclen registros|
| [HU007](HU007) - Configurar recordatorio de medicamentos  | Jennifer López   | SSe aplicaron las mismas correcciones estructurales de la HU005, ajustando la relación @ManyToOne en la clase Recordatorio. Se probó la persistencia de datos específicos por usuario, resolviendo el error donde se tomaban configuraciones de otros perfiles| No | Verificar la visualización correcta en el frontend y probar la sincronización entre la configuración guardada y el tiempo mostrado en la interfaz|

##  Daily N°7 - Sprint 2

###  Fecha: 24 / Octubre / 2025 - Hora: 8:00pm
***

* Asistente: Product Owner / Desarrollador: Deisy Jiménez 
* Asistente: Scrum Master / Desarrollador: Jennifer López

| HU Asignadas                                              | Desarrollador| ¿Qué ha hecho?  | ¿Hay bloqueantes? | ¿Qué voy a hacer?            |
|-----------------------------------------------------------|--------------|-----------------|-------------------|------------------------------|
| [HU005](HU005) - Configurar recordatorio de citas médicas | Deisy Jiménez   | Se inició la integración de las pantallas de configuración de cita médica en el frontend, conectándolas con los endpoints del backend. Durante la implementación, se detectó que la configuración de recordatorios se estaba aplicando de manera global a todos los usuarios en lugar de asignarse individualmente| Sí. El modelo Recordatorio no diferenciaba las configuraciones por usuario, lo que generaba sobreescritura de datos | Analizar la estructura de las entidades y ajustar las relaciones en el backend para que cada usuario tenga su propia configuración de recordatorios|
| [HU007](HU007) - Configurar recordatorio de medicamentos  | Jennifer López   | Se avanzó en la adaptación de las pantallas para el recordatorio de medicamentos, replicando la lógica de citas médicas. Sin embargo, el mismo problema de configuración global afectaba también esta HU, lo que impedía validar correctamente la funcionalidad individual por usuario| Sí. El modelo y el servicio compartían la misma limitación al no identificar correctamente al usuario en la configuración | Corregir la relación entre la configuración y el usuario en el backend antes de continuar con las pruebas en frontend|

##  Daily N°6 - Sprint 2

###  Fecha: 22 / Octubre / 2025 - Hora: 4:00pm
***

* Asistente: Product Owner / Desarrollador: Deisy Jiménez 
* Asistente: Scrum Master / Desarrollador: Jennifer López

| HU Asignadas                                              | Desarrollador| ¿Qué ha hecho?  | ¿Hay bloqueantes? | ¿Qué voy a hacer?            |
|-----------------------------------------------------------|--------------|-----------------|-------------------|------------------------------|
| [HU005](HU005) - Configurar recordatorio de citas médicas | Deisy Jiménez   | Inicie la creación de las pantallas en Flutter para la configuración de recordatorios de citas médicas dentro del tapbar de perfil| No | Continuar con la interfaz de configuración y preparar la lógica de conexión con el backend|
| [HU006](HU006) - Recibir notificación de citas médicas    | Jennifer López  | Empecé el desarrollo de la pantalla de notificaciones en el tapbar de perfil, estructurando los elementos visuales y la navegación básica| No| Implementar la lógica visual y estructural de las notificaciones, integrando sus componentes principales|
| [HU007](HU007) - Configurar recordatorio de medicamentos  | Jennifer López   | Desarrolló la interfaz correspondiente a la configuración de recordatorios de medicamentos, aplicando la nueva distribución de roles definida en el sprint| No | Ajustar la funcionalidad del diseño y avanzar en la definición de las acciones de guardado de recordatorios|
| [HU008](HU008) - Recibir notificación de medicamentos| Jennifer López  | Cree la entidad "Notificación" en el backend con sus atributos, repositorio y servicio base, estableciendo la estructura inicial para las operaciones respectivas| No | Probar la entidad en el backend y continuar con el desarrollo de la pantalla de notificaciones|

##  Daily N°5 - Sprint 2

###  Fecha: 20 / Octubre / 2025 - Hora: 11:30pm
***

* Asistente: Product Owner / Desarrollador: Deisy Jiménez 
* Asistente: Scrum Master / Desarrollador: Jennifer López

| HU Asignadas                                              | Desarrollador| ¿Qué ha hecho?  | ¿Hay bloqueantes? | ¿Qué voy a hacer?            |
|-----------------------------------------------------------|--------------|-----------------|-------------------|------------------------------|
| [HU005](HU005) - Configurar recordatorio de citas médicas | Deisy Jiménez   | Finalice junto con mi compañera la corrección de errores pendientes del sprint anterior, resolviendo los bloqueantes relacionados con la base de datos y no reconocimiento de la entidad Especialidad| No | Iniciar el desarrollo del Sprint 2 con la configuración de los recordatorios en el frontend de Flutter|
| [HU006](HU006) - Recibir notificación de citas médicas    | Deisy Jiménez   | Revisión de las entidades del backend y validación del funcionamiento correcto tras resolver la deuda técnica| No | Coordinar con el equipo el desarrollo de las pantallas de notificaciones|
| [HU007](HU007) - Configurar recordatorio de medicamentos  | Jennifer López  | Apoyo en la corrección de la duplicidad de datos y configuraciones del SDK, para completar la deuda técnica del Sprint 1| No | Preparar los archivos base en Flutter para iniciar las interfaces de configuración de recordatorios|
| [HU008](HU008) - Recibir notificación de medicamentos | Jennifer López  | Participación en la solución del error de actualización (pull) que impedía sincronizar las ramas, logrando con la compañera dejar el entorno Git totalmente funcional | No | Empezar a planificar la implementación de la entidad de notificación en el backend y el diseño en Flutter.|


##  Daily N°4 - Sprint 2

###  Fecha: 18 / Octubre / 2025 - Hora: 8:21am
***

* Asistente: Product Owner / Desarrollador: Deisy Jiménez 
* Asistente: Scrum Master / Desarrollador: Jennifer López

### Deuda técnica
| HU Asignadas                                              | Desarrollador| ¿Qué ha hecho?  | ¿Hay bloqueantes? | ¿Qué voy a hacer?            |
|-----------------------------------------------------------|--------------|-----------------|-------------------|------------------------------|
| [HU002](HU002) - Crear cita médica                        |Deisy Jiménez | Solución del bloqueante que impedia el reconocimiento del id de la especialidad, por tanto se logra el guardado exitoso de la cita medica en BD  | No | HU TERMINADA |
| [HU009](HU009) - Registrar medicamento                    |Jennifer López| Se logra conexión con backend, se solucionan errores presentados de formato y se logra correcto guardado en BD del mismo | No | HU TERMINADA |

##  Daily N°3 - Sprint 2

###  Fecha: 16 / Octubre / 2025 - Hora: 9:36am
***

* Asistente: Product Owner / Desarrollador: Deisy Jiménez 
* Asistente: Scrum Master / Desarrollador: Jennifer López

### Deuda técnica
| HU Asignadas                                              | Desarrollador| ¿Qué ha hecho?  | ¿Hay bloqueantes? | ¿Qué voy a hacer?            |
|-----------------------------------------------------------|--------------|-----------------|-------------------|------------------------------|
| [HU002](HU002) - Crear cita médica                        |Deisy Jiménez | Diseño del formulario de creación de cita médica con Flutter con validaciones | El frontend no reconoce el id de especialidad por lo tanto, no se esta guardando la cita creada | Solucionar bloqueante y continuar implementación del frontend|
| [HU009](HU009) - Registrar medicamento                    |Jennifer López| Diseño del formulario de registro de medicamento con validaciones | No | Conectar el frontend con el backend para guardarla en BD|



##  Daily N°2 - Sprint 2

###  Fecha: 14 / Octubre / 2025 - Hora: 9:20am
***

* Asistente: Product Owner / Desarrollador: Deisy Jiménez 
* Asistente: Scrum Master / Desarrollador: Jennifer López

| HU Asignadas                                              | Desarrollador| ¿Qué ha hecho?  | ¿Hay bloqueantes? | ¿Qué voy a hacer?            |
|-----------------------------------------------------------|--------------|-----------------|-------------------|------------------------------|
| [HU005](HU005) - Configurar recordatorio de citas médicas |Deisy Jiménez | Se diseño el mockup de la pantalla de recordatorio de citas médicas, se agregaron las entidades Recordatorio y tipoServicio, y en datos prueba se agrego el tipoServicio| No | Continuar con deuda técnica|
| [HU006](HU006) - Recibir notificación de citas médicas    |Deisy Jiménez | Se diseño el mockup de la pantalla de notificación de citas médicas| No |Continuar con deuda técnica|
| [HU007](HU007) - Configurar recordatorio de medicamentos  |Jennifer López| Se diseño el mockup de la pantalla de recordatorio de medicamentos| No |Continuar con deuda técnica|
| [HU008](HU008) - Recibir notificación de medicamentos     |Jennifer López| Se diseño el mockup de la pantalla de notificación de medicamentos| No |Continuar con deuda técnica|

### Deuda técnica
| HU Asignadas                                              | Desarrollador| ¿Qué ha hecho?  | ¿Hay bloqueantes? | ¿Qué voy a hacer?            |
|-----------------------------------------------------------|--------------|-----------------|-------------------|------------------------------|
| [HU002](HU002) - Crear cita médica                        |Deisy Jiménez | Diseño del formulario de creación de cita médica con Flutter | No | Continuar implementación del frontend|
| [HU009](HU009) - Registrar medicamento                    |Jennifer López| Continuar implementación del frontend con Flutter | No | Continuar implementación del frontend|

##  Daily N°1  - Sprint 2

###  Fecha: 12 / Octubre / 2025 - Hora: 8:00am
***

* Asistente: Product Owner / Desarrollador: Deisy Jiménez 
* Asistente: Scrum Master / Desarrollador: Jennifer López

Reunión general para socialización de cambios, solución de errores de ejecución del proyecto por problemas en Base de datos por duplicidad de ids, cambios no actualizados del backend, creacion de archivo .env por problemas de exposición de datos sensibles sugerido por GitGuardian

***
### Semana de Receso: Lunes 06 de Octubre 2025 - Sábado 11 de Octubre 2025
***