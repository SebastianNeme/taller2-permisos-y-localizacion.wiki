# Plan de implementación

## 1. Base del proyecto

- Crear Empty Compose Activity en Kotlin con minSdk 23.
- Configurar Navigation 3 y las rutas Inicio, Multimedia y Mapa.
- Mantener `MainActivity.kt` como punto de entrada sin composables.
- Crear `strings.xml` antes de construir las pantallas.

## 2. Multimedia

- Crear un estado Foto/Video.
- Implementar Photo Picker para selección.
- Implementar captura mediante Activity Result Contracts o CameraX.
- Mostrar imagen con tamaño fijo y `ContentScale` adecuado.
- Reproducir el video seleccionado o capturado.
- Manejar cancelación, URI nula y permiso rechazado.

## 3. Localización y mapa

- Solicitar ubicación precisa o aproximada.
- Obtener actualizaciones mediante Fused Location Provider.
- Centrar la cámara inicialmente y colocar el marcador actual.
- Agregar puntos válidos a una lista y renderizar la `Polyline`.

## 4. Sensor de luminosidad

- Registrar `Sensor.TYPE_LIGHT` durante el ciclo de vida visible.
- Liberar el listener al salir de la pantalla.
- Definir un umbral estable y evitar cambios rápidos cerca del límite.
- Aplicar estilos claro y oscuro al mapa.

## 5. Geocoding

- Buscar al finalizar la edición del texto.
- Ejecutar la conversión de forma asíncrona.
- Crear un marcador y animar la cámara si existe resultado.
- Mostrar un mensaje si no hay coincidencias.

## 6. Geocoding reverso

- Escuchar LongClick en el mapa.
- Convertir el `LatLng` pulsado en una dirección.
- Crear el marcador incluso si no se encuentra dirección, usando coordenadas como respaldo.

## 7. Verificación

- Probar en dispositivo o emulador con Google Play Services.
- Probar permisos aceptados y rechazados.
- Probar tema claro y oscuro.
- Probar con red disponible y sin red.
- Generar APK y ejecutar una instalación limpia antes de grabar el video.

