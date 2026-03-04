# generador-requerimientos-QA-Aprobaciones

Herramienta web (HTML estático, sin dependencias) para generar mensajes estandarizados de solicitud de aprobación de **Pull Requests** y **Releases**, listos para pegar en canales de comunicación del equipo (Teams, Slack, etc.).

---

## ¿Cómo usarlo?

1. Abre el archivo `generador-solicitudes.html` directamente en tu navegador.
2. Completa los campos disponibles:

   | Campo | Requerido |
   |---|---|
   | URL Historia de Usuario | ✅ |
   | URL Pull Request | ✅ (para PR) |
   | URL Release | ✅ (para Release) |
   | ID de Release | ✅ (para Release) |
   | Descripción extendida | ⬜ Opcional |

3. Haz clic en el botón según lo que necesites generar:
   - **Solicitud Pull Request** — genera el mensaje para aprobar el PR hacia QA.
   - **Solicitud Release** — genera el mensaje para aprobar el release.

4. Copia el Markdown generado con el botón **Copiar Markdown** y pégalo donde necesites.

> Si la descripción extendida se deja vacía, no aparecerá en el mensaje final.

---

## Notas

- No requiere instalación ni servidor. Solo abre el `.html` en el navegador.
- El mensaje generado respeta el formato Markdown estándar.
