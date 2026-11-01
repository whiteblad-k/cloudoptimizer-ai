# Política de Seguridad

Este repositorio maneja autenticación con OAuth de Google, variables de entorno sensibles y despliegues en Railway. Por ello, todas las vulnerabilidades de seguridad deben manejarse de forma privada antes de publicarse.

## Alcance

Esta política aplica a:

- Código de la aplicación y APIs TypeScript
- Integración con OAuth y gestión de sesiones
- Variables de entorno, secretos y configuración de despliegue
- Dependencias de runtime y build
- Configuraciones de infraestructura en Railway, Cloud Run o servicios equivalentes

## Reporte de vulnerabilidades

Si descubres una vulnerabilidad de seguridad en este proyecto:

1. No la publiques en un issue público.
2. Reporta la incidencia de forma privada usando la opción de GitHub Security Advisories:
   https://github.com/whiteblad-k/cloudoptimizer-ai/security/advisories/new
3. Si no puedes usar GitHub Security Advisories, contacta al mantenedor del proyecto a través de un canal privado previamente acordado.

Incluye la siguiente información:

- Descripción detallada del problema
- Pasos para reproducirlo
- Impacto potencial y alcance
- Versiones o ramas afectadas
- Cualquier prueba de concepto o evidencia
- Sugerencia de corrección si la tienes

Se responderá con confirmación en un plazo razonable y se trabajará de forma privada para evaluar y corregir la incidencia.

## Tiempos de respuesta

- Confirmación inicial: dentro de 5 días hábiles
- Evaluación inicial: dentro de 10 días hábiles
- Resolución estimada: según severidad y complejidad

## Prácticas de seguridad requeridas

### 1. Autenticación y autorización

- Validar siempre el `redirect_uri` contra una lista permitida.
- Usar `state` para prevenir CSRF en el flujo OAuth.
- Preferir PKCE en integraciones OAuth donde aplique.
- Validar códigos de autorización antes de intercambiarlos.
- No registrar tokens, códigos ni secretos en logs.
- Usar cookies `httpOnly`, `secure` y `sameSite` en producción.
- Mantener expiración y revocación de sesiones.

Ejemplo recomendado:

```ts
const allowedRedirectHosts = (process.env.ALLOWED_REDIRECT_HOSTS ?? '')
  .split(',')
  .map((h) => h.trim())
  .filter(Boolean);

function getSafeRedirectUrl(req: any): string {
  const proto = req.headers['x-forwarded-proto'] ?? req.protocol ?? 'http';
  const host = req.get('host');
  const baseUrl = `${proto}://${host}`;
  const hostname = new URL(baseUrl).hostname;

  if (!allowedRedirectHosts.includes(hostname)) {
    throw new Error('Invalid redirect host');
  }

  return `${baseUrl}/auth/google/callback`;
}
```

### 2. Manejo de secretos y configuración

- Nunca commitear archivos `.env`, claves, tokens ni secretos.
- Usar variables de entorno para producción.
- Mantener un archivo `.env.example` con valores ficticios o placeholders.
- Rotar secretos periódicamente, especialmente los relacionados con OAuth y JWT.
- Limitar permisos de acceso a los servicios y buckets de infraestructura.

Variables típicas del proyecto:

```env
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GEMINI_API_KEY=
RAILWAY_PUBLIC_DOMAIN=
ALLOWED_REDIRECT_HOSTS=
JWT_SECRET=
```

### 3. Validación de entradas y prevención de vulnerabilidades web

- Validar todos los inputs del lado del servidor.
- Usar Tipado estricto de TypeScript y validación de esquemas cuando aplique.
- Sanitizar contenido generado por usuarios antes de renderizarlo.
- Evitar inyección en queries y utilizar parámetros en consultas a base de datos.
- Validar `origin`, `referer` y `host` en endpoints sensibles.
- Usar rate limiting para endpoints de autenticación y APIs expuestas.

Ejemplo de validación mínima:

```ts
import { z } from 'zod';

const AuthRequestSchema = z.object({
  code: z.string().min(1),
  state: z.string().min(1),
});
```

### 4. HTTPS, headers y transporte

- Forzar HTTPS en producción.
- Habilitar cabeceras de seguridad como HSTS, CSP, X-Frame-Options y X-Content-Type-Options.
- Desactivar respuestas con información sensible en errores.
- Usar cookies seguras en entornos de producción.

Ejemplo:

```ts
app.use((req, res, next) => {
  res.setHeader('Strict-Transport-Security', 'max-age=31536000; includeSubDomains');
  res.setHeader('X-Frame-Options', 'DENY');
  res.setHeader('X-Content-Type-Options', 'nosniff');
  res.setHeader('Referrer-Policy', 'strict-origin-when-cross-origin');
  next();
});
```

### 5. Dependencias y mantenibilidad

- Mantener dependencias actualizadas.
- Ejecutar auditorías de seguridad con `npm audit` o herramientas equivalentes.
- Revisar dependencias con vulnerabilidades conocidas y aplicar parches de prioridad alta.
- Preferir lockfiles y revisiones periódicas de paquetes.

Comandos recomendados:

```bash
npm audit
npm audit fix
```

### 6. Registro y tratamiento de errores

- Registrar eventos relevantes de seguridad: login, fallos de autenticación, acceso no autorizado, intentos de abuso.
- No incluir tokens, secretos ni información interna en mensajes de error.
- Usar logging estructurado con un nivel adecuado para cada entorno.

## Checklist de despliegue seguro

Antes de desplegar o actualizar la aplicación, revisar:

- [ ] Secrets y variables de entorno configuradas correctamente
- [ ] `.env` no se encuentra en control de versiones
- [ ] HTTPS habilitado en producción
- [ ] Cookies con flags seguros (`secure`, `httpOnly`, `sameSite`)
- [ ] Rate limiting aplicado a endpoints sensibles
- [ ] OAuth y validación de `state` funcionando correctamente
- [ ] Dependencias auditadas y actualizadas
- [ ] CORS y redirect URLs restringidos adecuadamente
- [ ] Logging sin exposición de secretos
- [ ] Errors sanitizados

## Política de divulgación

- No se aceptan vulnerabilidades reportadas en issues públicos.
- La coordinación será privada y responsable hasta que la corrección esté lista.
- Cuando corresponda, la corrección puede publicarse en changelogs o notas de release sin exponer detalles sensibles del vector de ataque.

## Recursos recomendados

- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OAuth 2.0 Security Best Current Practice: https://datatracker.ietf.org/doc/html/draft-ietf-oauth-security-topics
- Node.js Security Guide: https://nodejs.org/en/docs/guides/security/
- Express Security Best Practices: https://expressjs.com/en/advanced/best-practice-security.html

## Última actualización

- 2026-11-01

Para cualquier duda o reporte de seguridad, usa el flujo privado de GitHub Security Advisories del repositorio.
