# Programación Multimedia y Dispositivos Móviles

La aplicación Android será de temática libre y deberá ser totalmente funcional y estar lo suficientemente probada como para no contener errores. La funcionalidad de la aplicación deberá cubrir los contenidos impartidos durante el primer y segundo trimestre. No obstante, podrán incorporarse otras funcionalidades no estudiadas o estudiadas parcialmente en clase, aunque su utilización deberá documentarse convenientemente.

En este sentido, para el desarrollo de la app deberán utilizarse:

* Lenguaje Kotlin idiomático
* La aplicación debe seguir las recomendaciones de diseño de Material 3
* Diferentes layouts y vistas (TextView, EditText, Button, Switch, Spinner, etc.) en función de las necesidades de la aplicación. Esto es, el alumno no deberá basarse en el mismo tipo de layouts y elementos para construir la interfaz, sino que utilizará algunos de los estudiados para demostrar su conocimiento y dotar de versatilidad la UI
* Se utilizará correctamente el control RecyclerView para mostrar listas de elementos en pantalla, utilizando de manera conveniente el adaptador asociado y el patrón de diseño ViewHolder
* Menú genérico de navegacion o Bottom Navigation
* Se incluirán además diálogos (Snackbar) para mostrar mensajes al usuario siempre que sea conveniente, además de cuadros de alerta (Material Design Alert Dialogs), correctamente maquetados, para mostrar ventanas de solicitud de información
* Se deberá internacionalizar correctamente la aplicación (dos idiomas mínimo, incluido el español)
* Uso correcto de arquitectura en Android: Patrón repositorio, ViewModel, Hilt 
* Utilización de Observables. Preferiblemente Flow, StateFlow o SharedFlow, aunque puede usarse LiveData
* Acceso a la galería (MediaStore) y cámara del dispositivo (CameraX)
* Comprobación y solicitud de permisos de tiempo de ejecución
* Fragmentos y Jetpack Navigation Component
* Uso de WorkerManager y Notifications

Opcionalmente se pueden incorporar los siguientes elementos:
* Login/Logout sobre Firebase. Podrá utilizarse la librería FirebaseUI para realizar iniciar/cerrar sesión con cuentas de Facebook, Twitter o Github
* Acceso a datos con Firestore
* Animaciones y elementos multimedia (vídeo, sonido)
* Almacenamiento en la nube con Cloud Storage
* Preferencias locales con DataStore
## Acceso a los datos
La persistencia local se podrá realizar mediante una base de datos Firebase Storage o combinando ésta con una base de datos local SQLite (utilizando la librería Room) para que la aplicación sea Offline First. En cualquier caso, se deberá documentar convenientemente la opción elegida e incluir el esquema y/o estructurad de la base de datos.

## Aplicación instalable
La aplicación debe estar compilada para ser instalada en un dispositivo Android. Se debe incluir obligatoriamente el fichero apk en el repositorio.