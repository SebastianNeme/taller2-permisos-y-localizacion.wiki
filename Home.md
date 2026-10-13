# Taller 2: permisos, localización y mapas en Android con Compose

Esta Wiki convierte la consigna del Campus Virtual en un plan verificable de desarrollo. La solución debe conservar el enfoque visto en clase: **Kotlin, Jetpack Compose, estado observable, Activity Result API, permisos en ejecución, Google Maps Compose, sensores y llamadas asíncronas a `Geocoder`**.

## Información general

- **Curso:** Computación móvil, Pontificia Universidad Javeriana.
- **Integrantes:** Sebastián Peralta Neme y Samuel Giraldo.
- **Fecha límite:** viernes 16 de octubre de 2026 a las 11:59 p. m.
- **Modalidad:** individual o en grupo de dos estudiantes.
- **Envíos:** se permiten varios, pero el Campus conserva únicamente el último.
- **Producto:** aplicación Android en Kotlin y Jetpack Compose.

## Alcance funcional

La aplicación comienza con una pantalla principal que contiene dos botones con iconos o imágenes.

### Pantalla multimedia

- Un selector cambia entre **Foto** y **Video**.
- En modo Foto se puede tomar una fotografía o seleccionarla con Photo Picker.
- En modo Video se puede grabar un video o seleccionarlo con Photo Picker.
- Antes de abrir la cámara se maneja el permiso solicitado en la rúbrica.
- La imagen o el video obtenido se presenta en el centro dentro de un contenedor de tamaño fijo.

### Pantalla de mapas

- Presenta Google Maps con un marcador en la ubicación actual.
- Usa estilo oscuro con baja luminosidad y estilo claro con alta luminosidad.
- Cada cambio de ubicación agrega un punto a una `Polyline` que representa el recorrido.
- Un cuadro de texto permite buscar una dirección con `Geocoder`, crear un marcador y mover la cámara.
- Una pulsación prolongada crea un marcador cuyo título es la dirección obtenida mediante geocodificación inversa.

## Matriz de evaluación

| Criterio | Evidencia que debe verse funcionando | Valor |
|---|---|---:|
| Cámara | Tomar foto y grabar video, solicitar permiso y mostrar el resultado | 25 % |
| Galería | Seleccionar foto y video y mostrar el resultado | 25 % |
| Ubicación actual | Mapa con marcador en la localización del dispositivo | 10 % |
| Sensor de luz | Cambio comprobable entre estilo claro y oscuro | 10 % |
| Recorrido | `Polyline` que crece al recibir cambios de ubicación | 10 % |
| Geocodificación | Texto a coordenadas, marcador y cámara centrada | 10 % |
| Geocodificación inversa | `LongClick`, coordenadas a dirección y título del marcador | 10 % |
| **Total** |  | **100 %** |

## Condiciones técnicas obligatorias

- Kotlin y Jetpack Compose.
- Arquitectura **Single Activity**.
- `MainActivity.kt` sin declaraciones `@Composable`; solo inicia el tema y llama al composable raíz.
- Textos visibles definidos en `strings.xml`.
- Navigation 3 versión 1.1.6 o superior.
- Ktor versión 3.5.2 o superior.
- Tema claro y oscuro para la aplicación.
- Composables reutilizables.
- La localización solicita siempre y de forma conjunta los permisos `ACCESS_FINE_LOCATION` y `ACCESS_COARSE_LOCATION`.

## Páginas de la Wiki

- [[Guía según las clases]]: decisiones tomadas a partir de las sesiones de permisos, cámara/galería y mapas.
- [[Configuración técnica]]: dependencias, permisos, recursos y estructura base.
- [[Plan de implementación]]: secuencia detallada, criterios de aceptación y cronograma.
- [[Entregables y verificación]]: pruebas finales, APK, código comprimido y video.
