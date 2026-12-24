# OWASP Juice Shop - Laboratorio de Auditoría Web

Entorno aislado en Docker para practicar auditoría web, identificación de vulnerabilidades OWASP Top 10 y documentación de remediaciones.

## Despliegue local (aislado en localhost)
Ejecuta: docker compose up -d
Abre: http://127.0.0.1:3000

## Hallazgos documentados
1. **Score Board expuesto (Security through Obscurity)**
   - Ubicación: /#/score-board
   - Remediación: No depender de rutas ocultas para seguridad; aplicar control de acceso en el backend.
2. **DOM XSS en el buscador (Cross-Site Scripting)**
   - Payload probado: <iframe src="javascript:alert(1)">
   - Remediación: Sanitizar y escapar entradas del usuario antes de renderizarlas en el DOM y usar una política CSP estricta.
