# Entregables y verificación

## Archivos obligatorios

1. Código fuente comprimido en ZIP o RAR.
2. APK de depuración ubicado normalmente en `app/build/outputs/apk/debug/app-debug.apk`.
3. Enlace de YouTube a un video de máximo seis minutos. El video no puede ser privado.

## Guion recomendado para el video

1. Presentar la estructura de carpetas y paquetes.
2. Mostrar la pantalla principal y la navegación.
3. Demostrar foto y video desde cámara.
4. Demostrar foto y video desde galería.
5. Mostrar el código responsable de cámara o CameraX.
6. Mostrar ubicación, estilos por luminosidad y `Polyline`.
7. Demostrar geocoding textual.
8. Demostrar geocoding reverso mediante LongClick.
9. Mostrar el código de Geocoder.
10. Cerrar mostrando el APK instalado y funcionando.

## Control de calidad

- El APK corresponde al último código fuente.
- El enlace de YouTube abre sin solicitar permisos del propietario.
- El video dura seis minutos o menos.
- Cada criterio de la rúbrica aparece en la demostración.
- La aplicación no depende de datos precargados para funcionar.
- Los errores de permisos, red y resultados vacíos se manejan de forma visible.

## Estado actual

| Entregable o control | Estado |
|---|---|
| Compilación de la rama multimedia | Verificada |
| Android Lint de la rama multimedia | Verificado, sin incidencias |
| APK provisional | Generado; debe regenerarse después de integrar mapas |
| Pruebas manuales de foto/video/cancelación/permisos | Pendientes con Samuel como revisor |
| Funciones de mapa y localización | Pendientes en la rama de Samuel |
| ZIP/RAR final | Pendiente |
| Video y enlace de YouTube | Pendientes |
