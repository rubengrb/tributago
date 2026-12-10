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

## Servicios autorizados por el token
- El token lista los recursos permitidos: SIRE (migeigv), control de comprobantes (controlcpe), guías de remisión (gem), envíos (enviossp) y control de mensajes (controlmsg), además de recursos aduaneros.
- No hay manual público de "control de mensajes - alertas" (controlmsg). No se sabe si da acceso al buzón; no se probó.

## SIRE: resultado
- La consulta de periodos del Registro de Compras (GET .../migeigv/libros/rvierce/padron/web/omisos/080000/periodos) responde HTTP 401 con el token válido.
- Causa: el 401 sale del servicio SIRE, no del token. Con el RUC de prueba, SOL no muestra el SIRE (la búsqueda "SIRE" no da resultados), es decir, el RUC no lo tiene habilitado.
- Servidor correcto: api-sire.sunat.gob.pe. La dirección apisire.sunat.gob.pe (sin guion) que aparece en algunos manuales no existe, tampoco desde un equipo con salida directa a internet.
- La prueba de SIRE solo se puede completar con un RUC que tenga SIRE.

## Lo que la API oficial no cubre
- No hay API pública documentada para buzón, deudas, multas, declaraciones pendientes ni pagos por hacer. Los manuales publicados cubren validez de comprobantes, SIRE, guías de remisión y recibos por honorarios.
- Esos datos están en SOL: buzón electrónico, "Revisión de mis deudas / Valores pendientes de pago" y "Consulta de Declaraciones Juradas y Pagos".
- SUNAT ya envía alertas por SMS y correo (datos de la ficha RUC) cuando llega una notificación nueva al buzón, y ofrece "Avisos electrónicos" por correo. Mantener esos datos actualizados es la base de cualquier alerta.
- Sin Clave SOL son públicos: el cronograma de vencimientos por último dígito del RUC y la consulta de RUC.

## Decisión de producto: alertas automáticas
Lo que más interesa al usuario son las alertas automáticas. Para lograrlo, el servidor lee SOL por el usuario cada cierto tiempo.
- Acceso mediante un usuario SOL secundario por cliente, solo con permisos de consulta (buzón, deudas, declaraciones). El usuario puede revocarlo.
- Credenciales cifradas en el servidor, separadas de los datos, con consentimiento por escrito dentro de la app.
- Lectura espaciada (1 o 2 veces al día) y un solo intento por inicio de sesión, para no bloquear la cuenta.
- Alertas solo de cambios: buzón nuevo, deuda o multa nueva, vencimiento cercano, declaración omitida.

## Pendiente
- Confirmar en SOL qué ve un usuario secundario (buzón, deudas, declaraciones).
- Probar la estabilidad de la lectura automática frente a los cambios de pantalla de SUNAT y a posibles bloqueos.
- Probar el servicio de control de mensajes (controlmsg) con rutas de solo lectura, si se decide.
- Probar la validación de comprobantes (no depende del SIRE).
- Revisión legal: consentimiento, Ley 29733 y términos de uso de SOL.

## Seguridad
- Las llamadas a SUNAT se hacen solo desde un servidor; las credenciales nunca van en la app.
- Usar un usuario SOL secundario para el uso normal y cambiar la clave principal tras las pruebas.
- Cambiar la clave SOL y regenerar el client_secret expuestos durante las pruebas.
