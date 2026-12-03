# Checkpoint 4 - Integraciones (Fernando Zapata)

Proyecto: asistente de gastos del hogar en n8n. Este workflow parte del Manager del Módulo 3 (chat con memoria en Google Sheets) y le agrega una rama de correo conectada a un CRM, una casilla y un canal del equipo.

Archivo: `checkpoint4_fernando_zapata.json` (Workflow > Download en n8n).

## Credenciales (OAuth2)

| Rol | Herramienta | Credencial |
|---|---|---|
| CRM | HubSpot | HubSpot OAuth2 API |
| Casilla de correo | Gmail | Gmail OAuth2 API |
| Canal del equipo | Slack | Slack OAuth2 API |

![Credentials en n8n](credentials.png)

## Rama de correo

![Workflow](workflow.png)

1. **Gmail Trigger**: lee los correos nuevos de la bandeja de entrada.
2. **¿Es auto-reply?** (IF): si el asunto contiene Auto-reply, Automatic reply, Out of office, Undeliverable, Respuesta automática o Fuera de la oficina, o si el remitente es no-reply / noreply / mailer-daemon, el correo se descarta. Así se corta el bucle de respuestas automáticas.
3. **AI Agent (correo)**: clasifica el correo (gasto, consulta u otro) y redacta una respuesta. Usa los mismos Workers del Módulo 2 para registrar o consultar gastos.
4. **Limpiar payload** (Set): deja solo from, subject, bodyText (recortado) y los datos del agente. El IF **¿Email válido?** detiene el flujo si el email viene vacío o mal formado (evita el error 400).
5. **Buscar contacto (HubSpot)**: busca por email antes de escribir. Si existe se actualiza, si no se crea (evita el error 409 por duplicados).
6. **Crear borrador (Gmail)**: la respuesta queda como borrador en el mismo hilo. No se envía nada sin revisión humana.
7. **Limpiar para Slack** (Set) y **Avisar al equipo (Slack)**: se envía un mensaje corto con remitente, asunto, categoría y acción en el CRM, sin el cuerpo completo ni adjuntos.

## Mínimo privilegio

- Gmail: solo se leen correos y se crean borradores. En la credencial se pueden limitar los scopes a `gmail.readonly` y `gmail.compose`.
- HubSpot: solo se usan contactos (buscar y crear o actualizar). Los scopes necesarios son `crm.objects.contacts.read` y `crm.objects.contacts.write`.
- Slack: solo se publica en un canal (`chat:write`).
- El agente no tiene herramientas para enviar correos ni borrar datos.

## Pruebas

Ejecuté el workflow desde el Gmail Trigger con correos de prueba enviados a mi propia casilla:

| Correo | Resultado |
|---|---|
| Asunto "Out of office" | El IF lo descarta y no pasa al agente. |
| Gasto de 12000 en farmacia (primera vez) | No existe en HubSpot, se crea el contacto, queda el borrador en Gmail y llega el aviso a Slack. |
| El mismo correo otra vez | La búsqueda encuentra el contacto y se actualiza, sin duplicarlo. |

Nota: para no tocar correos reales durante las pruebas, el trigger solo toma correos con `[CP4-PRUEBA]` en el asunto. Para usarlo con la casilla real basta con borrar ese filtro en el nodo Gmail Trigger.

## Cómo importarlo

En n8n: Workflows > Import from File > `checkpoint4_fernando_zapata.json`. Después hay que elegir las credenciales propias de Google Sheets, Gemini, Slack, Gmail y HubSpot, y los dos Workers del Módulo 2 en los nodos `registrar_gasto` y `consultar_gastos`.
