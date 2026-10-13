# Guía según las clases

Esta página resume las decisiones del plan que provienen de las sesiones del curso disponibles en el Campus Virtual.

## Sesión 6: permisos en Android

- Las aplicaciones parten sin permisos y trabajan dentro de un sandbox.
- Desde Android 6, los permisos sensibles se solicitan durante la ejecución y pueden revocarse después.
- El flujo debe distinguir permiso concedido, explicación al usuario y solicitud del permiso.
- La clase presenta Accompanist Permissions como integración con Compose, usando estado observable desde la interfaz.
- Para este taller se aplica el flujo a cámara y localización. Al solicitar localización se piden siempre, de forma conjunta, `ACCESS_FINE_LOCATION` y `ACCESS_COARSE_LOCATION`.

Aplicación en el proyecto: pedir el permiso cuando el usuario inicia la acción que lo necesita, manejar el rechazo y no ejecutar el recurso antes de recibir autorización.

## Sesión 8: cámara y galería

- La clase diferencia la cámara integrada con CameraX de la aplicación de cámara externa invocada mediante Intent.
- Para usar la aplicación externa se prepara una ubicación de archivo, se expone una `Uri` con `FileProvider` y se recibe el resultado con Activity Result API.
- El resultado fotográfico puede mostrarse con Coil y `AsyncImage`.
- Photo Picker permite escoger contenido de la galería sin solicitar acceso general al almacenamiento.

Aplicación en el proyecto: usar Activity Result API para foto y video, Photo Picker para selección y un contenedor central de tamaño fijo para el resultado.

## Sesión 10: Google Maps

- `GoogleMap` es el composable principal y dentro de él se agregan marcadores, `Polyline` y otras figuras.
- La cámara se controla mediante estado y puede animarse hacia un `LatLng`.
- Los controles y propiedades del mapa se configuran explícitamente.
- Una `Polyline` recibe una lista ordenada de puntos y representa trayectorias.
- Los estilos pueden cargarse desde Google Cloud o desde archivos JSON locales.

Aplicación en el proyecto: mantener en el `ViewModel` la posición actual, puntos del recorrido y marcadores de búsqueda; la pantalla convierte ese estado en elementos del mapa.

## Sensor de luminosidad

- `Sensor.TYPE_LIGHT` se consulta con `SensorManager` y `SensorEventListener`.
- El valor llega en `event.values[0]`.
- El sensor de luminosidad no requiere permiso.

Aplicación en el proyecto: registrar el listener durante la vida visible de la pantalla, liberar el registro al salir y seleccionar el estilo claro u oscuro a partir del valor en lux.

## Geocoder según la explicación del profesor

El flujo de ida es:

```text
texto → Geocoder.getFromLocationName(...) → Address → LatLng → marcador y cámara
```

El flujo inverso es:

```text
LongClick → LatLng → Geocoder.getFromLocation(...) → Address.getAddressLine(0) → título
```

La sesión propone convertir las APIs con callback en funciones suspendidas mediante `suspendCancellableCoroutine`:

```kotlin
suspend fun Geocoder.awaitGetFromLocationName(address: String): Address?
suspend fun Geocoder.awaitGetFromLocation(lat: Double, lng: Double): Address?
```

Estas funciones se llaman desde un `CoroutineScope`, preferiblemente el `viewModelScope`. El resultado actualiza el estado observado por Compose. Se deben contemplar lista vacía, error y cancelación.

## Orden conceptual que debe verse en el código

1. La pantalla produce un evento de usuario.
2. El `ViewModel` decide qué operación ejecutar.
3. Un repositorio o función de extensión habla con Android/Google Play Services.
4. El resultado vuelve como estado de UI.
5. Compose redibuja el marcador, la línea, el estilo o el contenido multimedia.

Este orden facilita explicar el código en el video y mantiene `MainActivity.kt` fuera de la lógica del taller.
