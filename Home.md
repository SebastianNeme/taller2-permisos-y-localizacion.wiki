# Especificaciones del Taller 2

Esta Wiki reúne la especificación verificable del **Taller 2 - Permisos, localización y mapas en Android con Compose** de Computación móvil.

## Información general

- **Fecha límite:** viernes 16 de octubre de 2026 a las 11:59 p. m.
- **Modalidad:** individual o grupo de dos estudiantes.
- **Envíos:** se permiten varios, pero solo se conserva el último.
- **Producto:** aplicación Android desarrollada con Kotlin y Jetpack Compose.

## Alcance funcional

La aplicación comienza con una pantalla principal que contiene dos botones con iconos o imágenes.

### Pantalla multimedia

- El primer botón abre una pantalla de foto y video.
- Un selector cambia entre Foto y Video.
- En modo Foto, el usuario puede tomar una fotografía o elegirla de la galería.
- En modo Video, el usuario puede grabar un video o elegirlo de la galería.
- Se solicita el permiso de cámara cuando corresponda.
- El contenido obtenido se muestra centrado y con tamaño fijo, sin depender de las dimensiones originales.

### Pantalla de mapas

- El segundo botón abre Google Maps.
- La ubicación actual se representa con un marcador.
- El mapa usa un estilo oscuro con baja luminosidad y uno claro con alta luminosidad.
- Cada cambio de ubicación añade un punto a una `Polyline` que representa el recorrido.
- Un campo de texto permite buscar una dirección con Geocoder; el resultado crea un marcador y centra la cámara.
- Una pulsación prolongada crea un marcador en el punto pulsado. Su título es la dirección obtenida mediante geocoding reverso.

## Rúbrica

| Criterio | Evidencia esperada | Valor |
|---|---|---:|
| Captura multimedia | Foto y video desde la cámara; permiso solicitado; contenido mostrado | 25 % |
| Selección multimedia | Foto y video desde la galería; contenido mostrado | 25 % |
| Ubicación actual | Mapa con marcador en la localización del usuario | 10 % |
| Sensor de luz | Dos estilos del mapa que cambian con la luminosidad | 10 % |
| Recorrido | `Polyline` actualizada al cambiar la ubicación | 10 % |
| Geocoding | Texto convertido en coordenadas, marcador y cámara centrada | 10 % |
| Geocoding reverso | LongClick convertido en dirección usada como título | 10 % |
| **Total** |  | **100 %** |

## Condiciones técnicas obligatorias

- Kotlin y Jetpack Compose.
- Single Activity.
- `MainActivity.kt` sin composables.
- Strings en `strings.xml`.
- Navigation 3 versión 1.1.6 o superior.
- Ktor versión 3.5.2 o superior.
- Tema claro y oscuro.
- Composables reutilizables recomendados.

Consulta también:

- [[Configuración técnica]]
- [[Plan de implementación]]
- [[Entregables y verificación]]

