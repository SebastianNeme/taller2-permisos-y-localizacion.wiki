# Plan de implementación detallado

Este plan corresponde al equipo conformado por **Sebastián Peralta Neme** y **Samuel Giraldo**. El trabajo se divide en dos frentes equivalentes: Sebastián lidera multimedia y Samuel lidera mapas y localización. Las decisiones de arquitectura, la integración, las pruebas y la entrega son responsabilidad conjunta. Cada fase tiene un responsable principal y un revisor para que ambos conozcan el proyecto completo.

## 0. Preparar la matriz de control

Antes de programar, crear un tablero con una fila por criterio de la rúbrica y estas columnas:

| Criterio | Responsable | Revisor | Evidencia para el video | Estado |
|---|---|---|---|---|
| Cámara 25 % | Sebastián | Samuel | Foto y video capturados y mostrados | Implementado; falta validación en dispositivo |
| Galería 25 % | Sebastián | Samuel | Foto y video seleccionados y mostrados | Implementado; falta validación en dispositivo |
| Ubicación 10 % | Samuel | Sebastián | Marcador en la ubicación actual | Pendiente |
| Luz 10 % | Samuel | Sebastián | Cambio comprobable de estilo | Pendiente |
| Ruta 10 % | Samuel | Sebastián | `Polyline` creciendo con el recorrido | Pendiente |
| Geocoding 10 % | Samuel | Sebastián | Pin de búsqueda y cámara centrada | Pendiente |
| Geocoding reverso 10 % | Samuel | Sebastián | Pin creado con dirección como título | Pendiente |

**Salida de la fase:** alcance congelado y criterios de aceptación visibles.

### Corte de avance: 13 de octubre de 2026

- La rama `feature/multimedia-sebastian` contiene la base Android, Navigation 3, Inicio, temas y el frente multimedia.
- Foto y video usan Activity Result, permiso de cámara y una URI de `FileProvider`.
- La galería usa Photo Picker con filtros separados para imagen y video.
- El selector se implementa como Switch Foto/Video y la vista previa conserva dimensiones fijas.
- Navigation 3 está en `1.1.7` y Ktor en `3.5.2`; existe un `HttpClientProvider` centralizado.
- La compilación y Android Lint pasan. Samuel debe ejecutar las pruebas manuales multimedia antes de integrar.
- La pantalla de mapas continúa como destino provisional hasta integrar `feature/mapas-samuel`.

### Organización del equipo

| Frente | Responsable principal | Responsabilidades | Revisión cruzada |
|---|---|---|---|
| Base e integración | Ambos | Arquitectura, Navigation 3, temas, `strings.xml`, dependencias y unión de ramas | Revisión conjunta |
| Multimedia | Sebastián | Permiso de cámara, foto, video, Photo Picker y visualización | Samuel ejecuta las seis pruebas multimedia |
| Mapas y localización | Samuel | Ubicación, mapa, sensor, `Polyline` y ambos tipos de geocodificación | Sebastián ejecuta las pruebas de mapa |
| Calidad y entrega | Ambos | Prueba integral, APK, código comprimido, video y entrega | Lista final firmada por ambos |

La persona responsable implementa y documenta la fase. La persona revisora lee el código, ejecuta los criterios de aceptación y registra los defectos antes de integrar. Ninguna funcionalidad se marca como terminada únicamente con la validación de quien la desarrolló.

## 1. Crear una base que compile

**Responsables:** Sebastián y Samuel. Sebastián configura el proyecto y Navigation 3; Samuel configura Maps, localización y los recursos iniciales. Ambos verifican que la rama base compile antes de separarse por frentes.

### 1.1 Proyecto y dependencias

1. Crear un proyecto Android con Kotlin y Jetpack Compose.
2. Definir `minSdk 23` o superior y el `compileSdk` indicado en [[Configuración técnica]].
3. Agregar Navigation 3, Ktor, Maps Compose, Play Services Location, Accompanist Permissions y el componente elegido para mostrar multimedia.
4. Sincronizar Gradle y ejecutar la pantalla vacía en un emulador o dispositivo.
5. Configurar Maps SDK for Android y comprobar que el mapa carga antes de implementar ubicación.

### 1.2 Estructura sugerida

```text
app/src/main/java/.../
├── MainActivity.kt
├── Taller2App.kt
├── navigation/
│   ├── AppRoute.kt
│   └── AppNavigation.kt
├── ui/
│   ├── home/HomeScreen.kt
│   ├── media/MediaScreen.kt
│   ├── media/MediaViewModel.kt
│   ├── map/MapScreen.kt
│   ├── map/MapViewModel.kt
│   ├── components/
│   └── theme/
├── location/
│   ├── LocationRepository.kt
│   └── LocationRepositoryImpl.kt
├── geocoding/
│   └── GeocoderExtensions.kt
├── sensor/
│   └── LightSensorObserver.kt
└── network/
    └── HttpClientProvider.kt
```

`MainActivity.kt` no declara funciones `@Composable`. Su responsabilidad termina en `setContent { Taller2Theme { Taller2App() } }`. El composable raíz y la navegación viven en archivos separados.

### 1.3 Recursos desde el principio

- Crear todos los textos de botones, mensajes, permisos, errores y descripciones en `res/values/strings.xml`.
- Crear `res/raw/map_style_light.json` y `res/raw/map_style_dark.json`.
- Crear `res/xml/file_paths.xml` si la captura con la aplicación de cámara usa `FileProvider`.
- Definir los temas claro y oscuro de la aplicación.

**Criterio de aceptación:** la app abre, muestra Inicio y navega a dos pantallas vacías sin cerrar la actividad.

## 2. Implementar Navigation 3 y la pantalla principal

**Responsable:** Sebastián. **Revisor:** Samuel.

1. Definir rutas estables para `Home`, `Media` y `Map`.
2. Crear un `rememberNavBackStack` en el composable raíz.
3. Renderizar cada destino con `NavDisplay` y entradas separadas.
4. Diseñar Inicio con dos tarjetas o botones grandes, cada uno con icono, texto y descripción accesible.
5. Verificar Atrás desde Multimedia y Mapa.

**Criterio de aceptación:** una sola `Activity`, navegación funcional y ninguna declaración composable dentro de `MainActivity.kt`.

## 3. Construir la pantalla multimedia

**Responsable:** Sebastián. **Revisor:** Samuel. Samuel debe probar cada ruta de captura y selección en el dispositivo destinado a la demostración.

### 3.1 Estado

Crear un estado único que incluya:

- modo activo: `PHOTO` o `VIDEO`;
- `Uri` del contenido actual;
- origen: cámara o galería;
- operación en progreso;
- error o mensaje para el usuario.

El selector Foto/Video limpia el resultado incompatible y actualiza las etiquetas de los dos botones: **Tomar/Grabar** y **Seleccionar**.

### 3.2 Permiso de cámara

Seguir el flujo explicado en la sesión de permisos:

1. Declarar `CAMERA` en el manifiesto.
2. Mantener un estado del permiso en Compose.
3. Si está concedido, lanzar la captura.
4. Si corresponde mostrar explicación, presentar el mensaje y un botón para continuar.
5. Si fue rechazado, mantener la pantalla utilizable y permitir volver a solicitarlo.

La solicitud se hace al pulsar el botón de captura, no al abrir la aplicación.

### 3.3 Captura con la aplicación de cámara

Para seguir el enfoque de la clase:

1. Crear un archivo temporal en el directorio dedicado de la app.
2. Obtener una `Uri` mediante `FileProvider`.
3. Usar `rememberLauncherForActivityResult` con el contrato de foto o video.
4. Lanzar la aplicación de cámara del dispositivo.
5. Guardar la `Uri` en el estado solo cuando el resultado sea exitoso.
6. Eliminar o ignorar el archivo temporal si la operación se cancela.

Esta implementación usa la aplicación de cámara instalada, como se explicó en la sesión 8. CameraX queda como alternativa si se decide integrar la vista previa dentro de la aplicación.

### 3.4 Selección desde galería

1. Usar Photo Picker con `PickVisualMedia`.
2. Solicitar `ImageOnly` en modo Foto y `VideoOnly` en modo Video.
3. Guardar la `Uri` retornada.
4. Si el usuario cancela, conservar la pantalla estable y mostrar un mensaje breve.

Photo Picker evita pedir un permiso general de almacenamiento en dispositivos compatibles.

### 3.5 Presentación del resultado

- Reservar un contenedor centrado con ancho y alto fijos.
- Para imágenes, usar `AsyncImage` con `ContentScale.Crop` o `Fit` según el diseño.
- Para videos, crear un composable reutilizable que reproduzca la `Uri` seleccionada o capturada.
- Liberar el reproductor al abandonar la composición.
- Mantener botones y selector visibles incluso cuando ya existe contenido.

**Pruebas de la fase:** foto de cámara, video de cámara, foto de galería, video de galería, cancelación y permiso rechazado.

**Criterio de aceptación:** las cuatro rutas producen contenido visible dentro del mismo contenedor fijo. Esto cubre el 50 % de la rúbrica.

## 4. Obtener la ubicación como flujo de datos

**Responsable:** Samuel. **Revisor:** Sebastián.

### 4.1 Permisos

1. Declarar `ACCESS_FINE_LOCATION` y `ACCESS_COARSE_LOCATION` en el manifiesto.
2. Solicitar siempre ambos permisos de forma conjunta mediante una única operación de permisos múltiples.
3. No implementar una solicitud independiente que pida solamente localización fina o solamente localización gruesa.
4. Si Android o el usuario concede únicamente ubicación aproximada, registrar ese resultado y explicarlo en la interfaz; esto no cambia que la solicitud original contiene ambos permisos.
5. No iniciar actualizaciones mientras no exista al menos un permiso de localización concedido.

### 4.2 Repositorio de ubicación

Encapsular `FusedLocationProviderClient` en `LocationRepository`:

- método para obtener la última ubicación conocida;
- flujo de actualizaciones mediante `LocationCallback` y `callbackFlow`;
- `LocationRequest` con intervalo razonable para una demostración caminando;
- cierre del callback en `awaitClose`;
- resultado expresado como estado de carga, dato o error.

El `MapViewModel` transforma cada `Location` en `LatLng`. La pantalla solo observa estado y dibuja.

**Criterio de aceptación:** con permiso concedido, aparecen coordenadas actuales en el estado y dejan de recibirse al salir de la pantalla.

## 5. Mostrar Google Maps y la posición actual

**Responsable:** Samuel. **Revisor:** Sebastián.

1. Crear `CameraPositionState` con `rememberCameraPositionState`.
2. Renderizar `GoogleMap` con controles y propiedades definidos explícitamente.
3. Cuando llega la primera posición válida:
   - crear o mover el marcador actual;
   - animar la cámara al punto con un zoom cercano a calles;
   - marcar la cámara como inicializada para no recentrarla en cada recomposición.
4. Mostrar estado de espera mientras llega la primera posición.
5. Mostrar una acción para reintentar cuando no hay proveedor o permiso.

**Criterio de aceptación:** el usuario ve su marcador y puede mover el mapa sin que la cámara vuelva al centro continuamente. Cubre el 10 % de ubicación.

## 6. Dibujar la ruta con `Polyline`

**Responsable:** Samuel. **Revisor:** Sebastián.

1. Mantener `routePoints: List<LatLng>` en `MapViewModel`.
2. Añadir un punto por actualización válida de ubicación.
3. Ignorar puntos duplicados y saltos claramente anómalos.
4. Limitar la cantidad de puntos si la sesión crece demasiado.
5. Renderizar `Polyline(points = routePoints, ...)` dentro de `GoogleMap`.
6. Conservar el marcador actual separado de los marcadores de búsqueda.

### Prueba de recorrido en el emulador

La ruta puede probarse completamente desde Android Emulator mientras la aplicación está abierta:

1. Ejecutar la aplicación en un AVD que incluya Google Play Services.
2. Conceder conjuntamente `ACCESS_FINE_LOCATION` y `ACCESS_COARSE_LOCATION`.
3. Abrir **Extended controls** con el botón de tres puntos del emulador.
4. Entrar en **Location > Routes**.
5. Crear una ruta con un punto inicial, un destino y, si se necesita, paradas intermedias. También se puede usar **Load GPX/KML** para cargar una ruta preparada.
6. Guardar la ruta, elegir una velocidad de reproducción y pulsar **Play route**.
7. Mantener visible la pantalla del mapa y comprobar que cada posición simulada llegue al `LocationCallback`.
8. Confirmar que el marcador actual se mueva y que `routePoints` agregue un nuevo `LatLng`.
9. Verificar visualmente que la `Polyline` crezca siguiendo el recorrido y no se reinicie durante las recomposiciones.
10. Detener la simulación con **Stop route** al finalizar.

Para una prueba corta también se pueden enviar puntos individuales desde **Location > Single points**, pero la opción **Routes** es la adecuada para demostrar actualizaciones continuas. Android Emulator permite repetir la reproducción y modificar su velocidad. Véase la [documentación oficial de Extended controls](https://developer.android.com/studio/run/emulator-extended-controls#location).

**Criterio de aceptación:** la línea aumenta mientras cambia la ubicación y no desaparece al recomponer la pantalla. Cubre el 10 % de recorrido.

## 7. Reaccionar al sensor de luminosidad

**Responsable:** Samuel. **Revisor:** Sebastián. La prueba debe realizarse en un dispositivo que tenga sensor de luminosidad.

Seguir el patrón mostrado en la sesión de mapas:

1. Obtener `SensorManager` y `Sensor.TYPE_LIGHT`.
2. Implementar `SensorEventListener`.
3. Registrar el listener al entrar en composición y liberarlo con `onDispose`.
4. Leer `event.values[0]` en lux.
5. Convertir el valor en `LIGHT` o `DARK` con umbral e histéresis para evitar parpadeos cerca del límite.
6. Cargar el JSON de estilo correspondiente y asignarlo a `MapProperties.mapStyleOptions`.
7. Si el dispositivo no tiene sensor de luz, mostrar un estado de respaldo controlable para la prueba.

El sensor no requiere permiso. El tema visual general de la aplicación y el estilo del mapa son estados relacionados, pero deben poder verificarse por separado.

**Criterio de aceptación:** al cubrir e iluminar el sensor, el mapa cambia entre dos estilos distinguibles sin recrear la actividad. Cubre el 10 % de luminosidad.

## 8. Implementar geocodificación de texto

**Responsable:** Samuel. **Revisor:** Sebastián.

La implementación debe seguir la secuencia de la clase: `Geocoder` → función suspendida → `ViewModel` → estado de UI.

### 8.1 Capa asíncrona

En `GeocoderExtensions.kt` crear funciones de extensión:

```kotlin
suspend fun Geocoder.awaitGetFromLocationName(query: String): Address?
suspend fun Geocoder.awaitGetFromLocation(lat: Double, lng: Double): Address?
```

Envolver las variantes con callback usando `suspendCancellableCoroutine`. Para versiones antiguas de Android, incluir la ruta compatible necesaria. Manejar lista vacía, excepción de E/S y cancelación.

### 8.2 Búsqueda desde la interfaz

1. Añadir un campo de texto y acción Buscar/Done.
2. Validar que el texto no esté vacío.
3. Desde `MapViewModel`, ejecutar la búsqueda en una corrutina apropiada.
4. Convertir `Address.latitude` y `Address.longitude` en `LatLng`.
5. Actualizar un `searchMarker` independiente del marcador actual.
6. Mover la cámara al resultado.
7. Mostrar mensaje visible si no existe coincidencia.

**Criterio de aceptación:** buscar “Universidad Javeriana” crea un pin en el resultado y centra la cámara. Cubre el 10 % de geocodificación.

## 9. Implementar geocodificación inversa con LongClick

**Responsable:** Samuel. **Revisor:** Sebastián.

1. Definir `onMapLongClick` en `GoogleMap`.
2. Enviar el `LatLng` pulsado al `MapViewModel`.
3. Ejecutar `awaitGetFromLocation(lat, lng)` fuera del hilo principal.
4. Usar `address.getAddressLine(0)` como título.
5. Crear un marcador específico para el LongClick.
6. Si no hay dirección, conservar el marcador y usar las coordenadas como texto de respaldo.
7. Evitar que una respuesta anterior sobrescriba una pulsación más reciente.

**Criterio de aceptación:** una pulsación prolongada crea el marcador exactamente en el punto y su ventana de información muestra la dirección. Cubre el último 10 %.

## 10. Integrar Ktor y revisar requisitos transversales

**Responsables:** Sebastián y Samuel. Sebastián verifica Navigation 3, Ktor, temas y textos; Samuel verifica ciclo de vida, liberación de recursos y estados del mapa.

La rúbrica exige Ktor 3.5.2 o superior aunque no define una operación de red concreta. Para dejar el requisito verificable:

1. Agregar `ktor-client-core` y `ktor-client-android`.
2. Crear un `HttpClientProvider` centralizado y compilable.
3. No inventar una dependencia funcional del taller a un servicio remoto.
4. Mostrar en el video la versión configurada en Gradle cuando se explique la estructura.

Revisar además:

- cero textos visibles escritos directamente en composables;
- temas claro y oscuro funcionales;
- estados de carga, error y permiso rechazado;
- recursos liberados en cámara, reproductor, ubicación y sensor;
- orientación y navegación sin pérdida inesperada del estado principal.

## 11. Prueba integral por escenarios

La prueba se realiza en pareja. Primero cada integrante valida el frente del otro y luego ambos ejecutan el recorrido completo en el mismo APK.

Ejecutar la siguiente matriz en un dispositivo con Google Play Services:

| Escenario | Acción | Resultado esperado |
|---|---|---|
| Primer inicio | Negar cámara | Mensaje claro; la app no se cierra |
| Segundo intento | Conceder cámara | Se abre la aplicación de cámara |
| Foto | Capturar y aceptar | Imagen centrada y de tamaño fijo |
| Video | Grabar y aceptar | Video visible y reproducible |
| Galería | Elegir foto y video | Ambos tipos se presentan correctamente |
| Ubicación | Conceder precisa | Marcador actual y cámara inicial centrada |
| Recorrido | Cambiar ubicación | `Polyline` conserva y agrega puntos |
| Luz | Cubrir/iluminar sensor | Estilo oscuro/claro distinguible |
| Buscar | Escribir una dirección | Pin de búsqueda y cámara movida |
| LongClick | Mantener pulsado un punto | Pin con dirección como título |
| Rotación/retorno | Cambiar configuración o volver | No hay cierre ni recursos duplicados |

Después de corregir un error, repetir el escenario afectado y una pasada breve del flujo completo.

## 12. Cronograma hasta la entrega

### Martes 13 de octubre

| Sebastián | Samuel | Trabajo conjunto |
|---|---|---|
| Crear el proyecto, configurar Navigation 3 y construir Inicio | Configurar Maps SDK, Play Services Location y mapa mínimo | Acordar estructura, temas, `strings.xml`, estados compartidos y convenciones de Git |
| Preparar rutas y componentes comunes | Preparar permisos y repositorio de ubicación | Ejecutar la primera compilación y etiquetar la base estable |

### Miércoles 14 de octubre

| Sebastián | Samuel | Revisión cruzada |
|---|---|---|
| Implementar foto y video desde cámara | Implementar ubicación actual y marcador | Samuel prueba permiso, captura y cancelación de cámara |
| Implementar Photo Picker y visor fijo | Implementar acumulación de puntos y `Polyline` | Sebastián prueba permiso, marcador y recorrido |
| Corregir estados multimedia | Corregir ciclo de vida de actualizaciones | Integrar ambos frentes sobre la base estable |

### Jueves 15 de octubre

| Sebastián | Samuel | Trabajo conjunto |
|---|---|---|
| Completar pruebas multimedia y mejorar mensajes de error | Implementar sensor de luz y estilos del mapa | Revisar que temas, textos y navegación cumplan la rúbrica |
| Revisar el código de ubicación y mapas | Implementar geocodificación y geocodificación inversa | Resolver conflictos, compilar y ejecutar el flujo completo |
| Preparar evidencias del 50 % multimedia | Preparar evidencias del 50 % de mapas | Actualizar la matriz de control |

### Viernes 16 de octubre

1. **Samuel prueba el frente multimedia** y **Sebastián prueba el frente de mapas**.
2. Ambos ejecutan la prueba integral y priorizan únicamente defectos que afecten la rúbrica.
3. Sebastián genera el APK y prepara el archivo comprimido; Samuel verifica que ambos correspondan al último commit.
4. Samuel coordina el guion y el orden de la demostración; Sebastián verifica que se expliquen paquetes, composables, cámara y `Geocoder`.
5. Ambos participan en el video y deben poder explicar el frente que revisaron, además de su implementación principal.
6. Ambos verifican duración, funcionamiento del enlace y archivos finales antes de la entrega.
7. La entrega se realiza con margen antes de las 11:59 p. m.

## 13. Hitos de Git sugeridos

Trabajar con dos ramas principales de función: `feature/multimedia-sebastian` y `feature/mapas-samuel`. Las ramas deben mantenerse cortas y actualizarse desde la base antes de integrarse.

1. Ambos: `chore: configure Android Compose project`
2. Sebastián: `feat: add single-activity navigation shell`
3. Sebastián: `feat: implement camera and gallery multimedia flow`
4. Samuel: `feat: show current location on google map`
5. Samuel: `feat: draw traveled route as polyline`
6. Samuel: `feat: switch map style with light sensor`
7. Samuel: `feat: add forward and reverse geocoding`
8. Ambos: `fix: handle permissions cancellations and empty results`
9. Ambos: `docs: prepare delivery evidence and demo script`

Antes de integrar un cambio, el otro integrante debe revisar el diff, compilar la aplicación y ejecutar al menos el criterio de aceptación afectado.

## Definición de terminado

El taller está terminado cuando:

- los siete criterios de la rúbrica fueron probados y están marcados como completos;
- el APK instalado ejecuta exactamente el mismo código que se entrega;
- cada permiso rechazado deja una salida comprensible;
- el video demuestra funciones y código en seis minutos o menos;
- el ZIP/RAR, el APK y el enlace de YouTube están listos para cargar;
- una última revisión confirma Navigation 3, Ktor, Single Activity, `strings.xml` y temas claro/oscuro.
- Sebastián y Samuel revisaron el frente del otro y pueden explicar la arquitectura completa durante el video.
