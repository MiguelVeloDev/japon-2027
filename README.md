# Japón 2027

Planificador de viaje estático en GitHub Pages. Abre index.html o sirve la carpeta con un servidor HTTP.

## Guardado

Los borradores se guardan automáticamente en localStorage. Confirmar cambios crea la versión oficial en este dispositivo. Exportar incluye el borrador actual. Importar permite revisar antes de confirmar. La sincronización entre móviles y ordenadores requiere transferencia de JSON o el servidor compartido.

## Cotizaciones

El importe capturado conserva fechas, ocupación, unidad, moneda, fuente y fecha de captura. Si cambia el viaje permanece como referencia provisional. Actualizar cotización permite introducir una oferta nueva. La conversión a euros queda fijada con la cotización. Las tarifas anteriores sin metadatos completos conservan su importe y su sello de condiciones.

El cliente interpreta enlaces y texto pegado. Intenta leer metadatos HTML y JSON-LD solo si el navegador permite la consulta. Booking y Airbnb pueden bloquearla. No se garantiza extracción de disponibilidad ni precio. Los números internos sr_pri_blocks ya no se usan para nuevas capturas. Las estimaciones históricas se conservan. Una tarifa sin unidad identificada requiere completar el formulario. Los impuestos se indican como no especificados cuando no están disponibles.

## Servidor opcional

Requiere Node.js 24, almacenamiento persistente para server/japon.sqlite y salida HTTPS hacia los dominios permitidos. Ejecutar node server/server.mjs desde la raíz. Escucha en 127.0.0.1:8791. Sirve esta misma aplicación con /api/info para lectura pública de metadatos y /api/trip para guardar el viaje compartido. Desplegar detrás de un proxy HTTPS con autenticación para el grupo. El nombre visible no autentica. Hacer copias de SQLite con el servidor detenido. GitHub Pages no ejecuta este servidor.

No se incluyen credenciales ni integración comercial con API de Booking o Airbnb. La lectura pública puede fallar por contenido dinámico o restricciones del proveedor. Nunca se presenta como disponibilidad confirmada. La API comercial de precios queda pendiente de proveedor autorizado, credenciales y despliegue.

## Comprobaciones

Pruebas de lógica de recuperación de borrador, hotel tras recarga, cotización fija con aviso tras cambiar noches, identidad de paradas repetidas, asociación de trayectos al reordenar, exportación e importación y fallo de almacenamiento. No equivalen a una prueba visual completa en dispositivos reales ni a una extracción verificada contra Booking/Airbnb.
