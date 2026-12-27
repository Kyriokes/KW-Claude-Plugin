# KW-Claude-Plugin

Plugin de KeyWords para Claude Code, para que cualquier usuario de KeyWords lo instale sin acceso al código de la app.

## Instalación (usuario final)

1. En KeyWords: **Mi perfil → Conectar Claude Code → Generar token**, copiar el token y correr en una terminal el comando que aparece: pide el token al ejecutarse, para que no quede escrito en el historial. Eso conecta el servidor MCP con tu cuenta.
2. En Claude Code:
   ```
   /plugin marketplace add Kyriokes/KW-Claude-Plugin
   /plugin install keywords@keywords
   ```
3. Tener la extensión **Claude in Chrome** conectada y la sesión iniciada en los portales donde vayas a postular.
4. Decirle a Claude: "postulá mi cola" (o `/postular`).
5. Después de enviar, preguntarle "¿a quién le tengo que escribir?" o contarle "me respondieron de Acme" (o `/seguimiento`). Claude redacta y anota; los mails los mandás vos. Necesita KeyWords con el servidor MCP `0.4.0` o posterior; no usa Chrome.

## Contenido

- `.claude-plugin/marketplace.json`: catálogo con un solo plugin.
- `plugins/keywords/skills/postular/SKILL.md`: el flujo de postulación y sus reglas (confirmación antes de cada envío, sin LinkedIn ni Indeed, sin cuentas ni contraseñas).
- `plugins/keywords/skills/seguimiento/SKILL.md`: qué hacer después de enviar: a quién escribirle, qué contestó la empresa y las entrevistas (nunca manda un mail, un "sí" por postulación).

El plugin no trae el servidor MCP: se agrega en el paso 1 con el token personal, así el token no queda en archivos del plugin.

## Probarlo localmente

```
/plugin marketplace add ./
/plugin install keywords@keywords
```
