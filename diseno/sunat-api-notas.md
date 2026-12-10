# Notas de integración con la API de SUNAT

Hallazgos de las pruebas del 10/12/2026. No contiene credenciales ni datos personales.

## Credenciales
- Se generan una sola vez en SOL: "Credenciales de API SUNAT" > "Gestión Credenciales de API SUNAT".
- Se registra una aplicación (nombre, URL, servicios y alcance Web) y SOL entrega un Id y una Clave (client_id y client_secret).
- Marcar solo los servicios necesarios (SIRE, Control de mensajes, consulta de comprobantes). La lista incluye servicios de aduanas que no se usan.
- Nunca compartir el Id, la Clave ni la clave SOL por chat ni en capturas.

## Inicio de sesión (token)
- Servicio: POST https://api-seguridad.sunat.gob.pe/v1/clientessol/{client_id}/oauth2/token/
- Cuerpo (x-www-form-urlencoded): grant_type=password, scope=https://api-sire.sunat.gob.pe, client_id, client_secret, username, password.
- **username = RUC + usuario SOL, pegados, sin espacio.** Con un espacio SUNAT responde HTTP 400 "Error en la autenticacion del usuario" aunque los datos sean correctos. Un manual lo muestra con espacio; no funciona.
- El usuario SOL es el que muestra SOL en el menú del nombre (arriba a la derecha), junto a "Usuario". No es el DNI.
- password = clave SOL.
- Respuesta: HTTP 200 con access_token (tipo JWT) que vence en 3600 s.
- Los intentos fallidos pueden bloquear la clave SOL: no repetir intentos a ciegas.

## Pendiente de aclarar
- La consulta de periodos del Registro de Compras (GET .../migeigv/libros/rvierce/padron/web/omisos/080000/periodos) responde HTTP 401 con el token válido.
- Los manuales del SIRE escriben el servidor como apisire.sunat.gob.pe (sin guion), pero esa dirección no respondió desde nuestro entorno; api-sire.sunat.gob.pe sí responde (con el 401).
- Falta probar: desde un equipo con salida directa a internet, la otra dirección, el alcance del token y los servicios de mensajes y de validez de comprobantes.

## Seguridad
- Las llamadas a SUNAT se hacen solo desde un servidor; las credenciales nunca van en la app.
- Usar un usuario SOL secundario para el uso normal y cambiar la clave principal tras las pruebas.
