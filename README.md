# Tributa GO

App para ver tu salud tributaria (índice de 0 a 100), el buzón SUNAT y tus plazos con recordatorios.
Hoy es un prototipo interactivo instalable como PWA (funciona sin conexión).

## Probarla
Abre la página publicada en el celular y usa "Agregar a la pantalla de inicio".

## Contenido
- `index.html`: la app (un solo archivo).
- `manifest.webmanifest` y `sw.js`: lo que la hace instalable y disponible sin conexión.
- `icons/`: íconos provisionales.
- `diseno/`: sistema de diseño (tokens y guía).

## Seguridad
Este repositorio no contiene credenciales. El usuario SOL, la clave y los datos de acceso a SUNAT
van en un archivo `.env` local (ignorado por git) y las consultas a SUNAT se harán siempre desde un servidor.
