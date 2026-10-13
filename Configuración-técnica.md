# Configuración técnica

## Versiones de referencia

Estas versiones satisfacen la rúbrica y permiten un proyecto reproducible:

| Componente | Versión recomendada |
|---|---:|
| Android Gradle Plugin | 9.1.1 |
| Gradle | 9.3.1 |
| Kotlin | 2.4.10 |
| compileSdk / targetSdk | 37 |
| minSdk | 23 o superior |
| Navigation 3 | 1.1.7 |
| Ktor | 3.5.2 |
| Maps Compose | 8.4.0 |
| Play Services Location | 21.4.0 |

El requisito del profesor es Navigation 3 >= 1.1.6 y Ktor >= 3.5.2. Las demás versiones son una configuración recomendada.

## Dependencias

```toml
[versions]
navigation3 = "1.1.7"
ktor = "3.5.2"
mapsCompose = "8.4.0"
playServicesLocation = "21.4.0"

[libraries]
androidx-navigation3-runtime = { module = "androidx.navigation3:navigation3-runtime", version.ref = "navigation3" }
androidx-navigation3-ui = { module = "androidx.navigation3:navigation3-ui", version.ref = "navigation3" }
ktor-client-core = { module = "io.ktor:ktor-client-core", version.ref = "ktor" }
ktor-client-android = { module = "io.ktor:ktor-client-android", version.ref = "ktor" }
maps-compose = { module = "com.google.maps.android:maps-compose", version.ref = "mapsCompose" }
play-services-location = { module = "com.google.android.gms:play-services-location", version.ref = "playServicesLocation" }
```

## Permisos

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

Consideraciones:

- La cámara y la ubicación requieren permisos durante la ejecución.
- Para la ubicación se solicitan siempre y en una misma operación `ACCESS_FINE_LOCATION` y `ACCESS_COARSE_LOCATION`; no se implementa un flujo que pida únicamente uno de los dos.
- El Photo Picker permite seleccionar fotos y videos sin pedir acceso general a la biblioteca en Android moderno.
- Geocoder no requiere un permiso propio. La ubicación actual sí requiere permiso de localización.
- Deben contemplarse estados de permiso concedido, rechazado y rechazado permanentemente.

## Estado verificado en el repositorio

- `MainActivity.kt` no declara funciones `@Composable`.
- Los textos visibles actuales viven en `res/values/strings.xml`.
- Los temas claro y oscuro están definidos.
- Ktor se centraliza en `network/HttpClientProvider.kt` para que el requisito sea visible aunque el taller no defina una llamada de red concreta.
- Los comandos `:app:assembleDebug` y `:app:lintDebug` finalizan correctamente en la rama multimedia.

## Google Maps API key

1. Crear un proyecto en Google Cloud.
2. Habilitar Maps SDK for Android.
3. Crear una API key.
4. Agregarla en `local.properties` como `MAPS_API_KEY=TU_API_KEY`.
5. Exponerla al `AndroidManifest.xml` desde la configuración Gradle del proyecto.

## Geocoder

- Geocoding: `getFromLocationName()` convierte texto en objetos `Address` con latitud y longitud.
- Geocoding reverso: `getFromLocation()` convierte coordenadas en objetos `Address`.
- Desde API 33 se deben preferir las variantes asíncronas con `Geocoder.GeocodeListener`.
- Las llamadas deben manejar lista vacía, error del servicio y ausencia de implementación (`Geocoder.isPresent()`).
- El resultado es aproximado; no debe asumirse exactitud absoluta.
