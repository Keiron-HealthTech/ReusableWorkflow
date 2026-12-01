# Login y permisos para apps nuevas

Guía para los equipos cuya app necesita que los usuarios inicien sesión, o una API que necesita
saber quién la llama y qué puede hacer. Complementa la guía de despliegue
([`nueva-app-eks.md`](nueva-app-eks.md)).

Los ejemplos están en TypeScript (NestJS y Next.js), el estándar de Keirón. Te recomendamos
fuertemente usarlo: cualquier lenguaje funciona en un contenedor, pero con el mismo stack que el
resto es más fácil de mantener y de depurar.

Si trabajas con un agente de IA, instala la skill de la sección 9: revisa tu repo, implementa el
login y los permisos con los ejemplos de la sección 5 y te deja lista la solicitud para tech-ops.

## 1. Cómo funciona

Keirón tiene dos servicios centrales, administrados por tech-ops:

- **Autenticación:** cuentas de usuario, contraseñas y segundo factor (2FA). El login entrega un
  **token** (JWT) con vencimiento. No hay refresh token: cuando vence, el usuario vuelve a
  iniciar sesión.
- **Autorización:** roles y permisos. Un permiso es una **acción** sobre un **recurso**, por
  ejemplo `read` sobre `revenue:invoice`. Los roles agrupan permisos y se asignan a usuarios.

Tu app consulta a autorización con `check-permissions`: le manda el token del usuario y el
permiso que necesita, y recibe sí o no. **Esa misma consulta valida el token**: si el token es
falso, está alterado o venció, autorización responde `401`. Por eso tu app no valida firmas ni
recibe la clave con que se firman los tokens: nunca pidas `JWT_SECRET`.

Tu app **no guarda usuarios ni contraseñas, ni administra roles**. Los equipos no tienen acceso al
código ni a las bases de datos de auth; lo que necesites se pide a tech-ops (sección 6).

## 2. Qué forma tiene tu app

| Forma | Ejemplo | Qué aplica |
|---|---|---|
| **Backend puro (API)** | API NestJS o Express que recibe requests con `Authorization: Bearer <token>` | Reglas comunes |
| **Backend + frontend** | Next.js, o una SPA con su propio backend | Login y sesión, más las reglas comunes en cada endpoint del backend |
| **Frontend puro** | SPA estática sin backend propio | No se soporta: agrega un backend (ver abajo) |

### Reglas comunes (todo backend)

1. **Todo endpoint del backend consulta `check-permissions` antes de ejecutar**, salvo los que
   declares explícitamente públicos (el healthcheck). No importa si el endpoint solo lee: si no es
   público, tiene permiso.
2. Cada endpoint **declara** su permiso. Un endpoint sin permiso declarado responde `403` por
   defecto, para que una ruta nueva nunca quede abierta por olvido.
3. Respuestas: token ausente o rechazado por autorización → `401`; `can: false` → `403`.
4. **Falla cerrado:** si autorización no responde (timeout de 3 s) o responde algo inesperado,
   responde `503` sin ejecutar nada. Nunca dejes pasar porque auth no contesta.
5. **Quién es el usuario:** después de un `check-permissions` con `can: true` puedes leer el `id`
   del contenido del token (autorización acaba de validarlo). Nunca lo leas antes. Para el email
   o el nombre, usa lo que guardaste en la sesión al hacer login o `GET /authentication/me`.
6. Si otro sistema (un ETL, otro backend) llama a tu API, ese sistema usa un **usuario de
   servicio** propio con permisos mínimos, que se pide a tech-ops. Nunca el token de una persona.
7. Nunca registres tokens, contraseñas ni códigos 2FA en los logs.

### Backend + frontend: login y sesión

El token **nunca llega al navegador**. El navegador solo recibe una cookie cifrada, que no puede
leer; el token queda dentro de esa cookie y solo tu backend lo descifra para llamar a
autorización. Es el patrón que recomienda OWASP: un token en `localStorage` lo puede leer
cualquier script de la página, incluido uno inyectado por un ataque XSS.

1. El formulario de login le envía email y contraseña **a tu backend**. El navegador nunca llama
   directo al servicio de auth: así el token no pasa por el navegador.
2. Tu backend llama a `POST <AUTH_SERVICE_URL>/authentication/login`. Si responde que falta el
   código 2FA, pide el código al usuario y reintenta.
3. Si el login es correcto, tu backend consulta el permiso de entrada a la app
   (`login` sobre `<equipo>:<app>`, sección 3). Si no es `true`, responde `403` y no crees la
   sesión.
4. Guarda el token en una **sesión cifrada en cookie**: `httpOnly`, `secure`, `sameSite=lax`, que
   vence junto con el token. Nunca devuelvas el token en una respuesta.
5. Cada endpoint del backend (route handler, server action, API) lee el token de la sesión y
   aplica las reglas comunes con el permiso de esa acción.
6. Logout: borra la sesión. El token no se revoca en el servicio; por eso la sesión no dura más
   que el token.
7. **Mismo mensaje para todo error de credenciales:** "Email o contraseña incorrectos", tanto si
   la contraseña está mal como si el usuario no existe. Un mensaje distinto permite averiguar qué
   emails tienen cuenta.

Ocultar botones según el rol es solo comodidad visual: la seguridad la da el chequeo en el
backend.

### Frontend puro

Una app sin backend no puede guardar el token fuera del alcance del navegador ni chequear permisos
en un lugar que el usuario no controle. Agrégale un backend: lo más simple es usar Next.js y poner
el login y las llamadas en route handlers. Si tu front solo consume la API de otro equipo,
plantéalo en la solicitud y tech-ops lo evalúa.

## 3. Permisos: tu propuesta y el estándar

La tabla de permisos que mandas es una **propuesta**. tech-ops la revisa y puede pedir cambios de
nombres o de alcance para que quede con el estándar de la empresa. Reglas para armarla:

- **Recurso:** `<equipo>:<cosa>`, en minúscula y kebab-case, en singular. El equipo es el dueño de
  la app (por ejemplo `revenue`); la cosa es la entidad sobre la que se actúa (`invoice`,
  `customer`).
- **Entrada a la app:** acción `login` sobre `<equipo>:<app>`, por ejemplo `login` sobre
  `revenue:billing-admin`. Solo para apps con login; las APIs puras no la usan.
- **Acciones:** `read`, `create`, `update`, `delete`, y `login` para la entrada. `manage` (todo)
  solo para un rol de administrador y con justificación. No inventes acciones nuevas sin
  consultarlo.
- **Un permiso por endpoint.** Si el permiso depende de la entidad (por ejemplo, solo los
  registros de un flujo), se manda en `context` y la regla del rol lleva la condición; descríbelo
  en la solicitud.
- **Roles:** pocos, con nombre `<App> <función>` y el mínimo de permisos que esa función necesita.

Ejemplo para una app `billing-admin` del equipo `revenue`:

| Endpoint | Permiso |
|---|---|
| Login | `login` sobre `revenue:billing-admin` |
| `GET /invoices`, `GET /invoices/:id` | `read` sobre `revenue:invoice` |
| `POST /invoices` | `create` sobre `revenue:invoice` |
| `PATCH /invoices/:id` | `update` sobre `revenue:invoice` |

| Rol | Permisos |
|---|---|
| `Billing Admin lector` | `login` sobre `revenue:billing-admin`; `read` sobre `revenue:invoice` |
| `Billing Admin editor` | lo del lector, más `create` y `update` sobre `revenue:invoice` |

## 4. Variables de entorno

Estas son las variables que agrega la auth; tu app suma las suyas como cualquier otra (sección 5
de la guía de despliegue). Cuáles de estas usa depende de su forma. Los valores los carga
tech-ops en Doppler; en el repo solo van los nombres, en `.env.example`.

| Variable | Quién la usa | Para qué |
|---|---|---|
| `PLATFORM_AUTHORIZATION_URL` | Todo backend | Base del servicio de autorización |
| `AUTH_SERVICE_URL` | Apps con login, o que llamen a `/authentication/me` | Base del servicio de autenticación |
| `<APP>_APPLICATION` | Apps con login | Identificador de aplicación para el login (ej. `BILLING_ADMIN_APPLICATION`). Lo entrega tech-ops. |
| `SESSION_SECRET` | Apps con login | Clave de la cookie de sesión |

Los recursos y acciones van fijos en el código, junto a cada endpoint.

Si falta alguna en producción, la app **no debe arrancar** (falla con un mensaje que nombre la
variable). Para desarrollo local, apunta `PLATFORM_AUTHORIZATION_URL` a un stub local que
responda `{ "data": { "can": true }, "success": true }`; nunca dejes un modo sin auth que se
pueda activar en producción.

## 5. Ejemplos de código

TypeScript con `fetch` (Node 18 o superior). En otro lenguaje o framework, la lógica es la misma.

### Cliente de autorización (todo backend)

```ts
// src/auth/authz.ts
export type Permission = {
  resource: string;
  action: string;
  context?: Record<string, unknown>;
};

export class TokenRejectedError extends Error {}
export class AuthzUnavailableError extends Error {}

const AUTHZ_URL = process.env.PLATFORM_AUTHORIZATION_URL!.replace(/\/+$/, '');

// true/false según el permiso. TokenRejectedError → 401; AuthzUnavailableError → 503.
export async function checkPermission(token: string, permission: Permission): Promise<boolean> {
  let res: Response;
  try {
    res = await fetch(`${AUTHZ_URL}/check-permissions`, {
      method: 'POST',
      headers: { authorization: `Bearer ${token}`, 'content-type': 'application/json' },
      body: JSON.stringify(permission),
      signal: AbortSignal.timeout(3000),
    });
  } catch (error) {
    throw new AuthzUnavailableError('check-permissions no respondió', { cause: error });
  }
  if (res.status === 401) throw new TokenRejectedError('Token rechazado por autorización');
  if (!res.ok) throw new AuthzUnavailableError(`check-permissions respondió HTTP ${res.status}`);

  // Respuesta: { data: { can, comment }, success: true }
  const body = await res.json().catch(() => undefined);
  if (typeof body?.data?.can !== 'boolean') {
    throw new AuthzUnavailableError('Respuesta inesperada de check-permissions');
  }
  return body.data.can;
}

// Solo después de un checkPermission con can: true para este mismo token.
export function userIdFromCheckedToken(token: string): string {
  const payload = JSON.parse(Buffer.from(token.split('.')[1], 'base64url').toString());
  return payload.id;
}
```

### Backend puro con NestJS

Cada endpoint declara su permiso con un PRB (*permissions request builder*: arma el permiso a
partir del request). El guard se registra global, así que una ruta sin `@CheckPermissions` ni
`@Public` responde `403`.

```ts
// src/auth/check-permissions.decorator.ts
import { SetMetadata } from '@nestjs/common';
import type { Request } from 'express';
import type { Permission } from './authz';

export type PermissionsRequestBuilder = (req: Request) => Permission;

export const PRB_KEY = 'prb';
export const IS_PUBLIC_KEY = 'isPublic';
export const CheckPermissions = (prb: PermissionsRequestBuilder) => SetMetadata(PRB_KEY, prb);
export const Public = () => SetMetadata(IS_PUBLIC_KEY, true);
```

```ts
// src/auth/invoice.prb.ts
import type { PermissionsRequestBuilder } from './check-permissions.decorator';

export const readInvoicePRB: PermissionsRequestBuilder = () => ({
  resource: 'revenue:invoice',
  action: 'read',
});

export const updateInvoicePRB: PermissionsRequestBuilder = () => ({
  resource: 'revenue:invoice',
  action: 'update',
});
```

```ts
// src/auth/permissions.guard.ts
import {
  CanActivate,
  ExecutionContext,
  ForbiddenException,
  Injectable,
  ServiceUnavailableException,
  UnauthorizedException,
} from '@nestjs/common';
import { Reflector } from '@nestjs/core';
import { checkPermission, TokenRejectedError, userIdFromCheckedToken } from './authz';
import { IS_PUBLIC_KEY, PRB_KEY, PermissionsRequestBuilder } from './check-permissions.decorator';

@Injectable()
export class PermissionsGuard implements CanActivate {
  constructor(private readonly reflector: Reflector) {}

  async canActivate(ctx: ExecutionContext): Promise<boolean> {
    const targets = [ctx.getHandler(), ctx.getClass()];
    if (this.reflector.getAllAndOverride<boolean>(IS_PUBLIC_KEY, targets)) return true;

    const prb = this.reflector.getAllAndOverride<PermissionsRequestBuilder>(PRB_KEY, targets);
    if (!prb) throw new ForbiddenException();

    const req = ctx.switchToHttp().getRequest();
    const header: string | undefined = req.headers.authorization;
    if (!header?.startsWith('Bearer ')) throw new UnauthorizedException();
    const token = header.slice('Bearer '.length);

    let can: boolean;
    try {
      can = await checkPermission(token, prb(req));
    } catch (error) {
      if (error instanceof TokenRejectedError) throw new UnauthorizedException();
      throw new ServiceUnavailableException();
    }
    if (!can) throw new ForbiddenException();

    req.userId = userIdFromCheckedToken(token);
    return true;
  }
}
```

```ts
// src/app.module.ts (extracto): el guard aplica a todas las rutas
import { Module } from '@nestjs/common';
import { APP_GUARD } from '@nestjs/core';
import { PermissionsGuard } from './auth/permissions.guard';

@Module({
  providers: [{ provide: APP_GUARD, useClass: PermissionsGuard }],
})
export class AppModule {}
```

```ts
// src/invoices/invoices.controller.ts (extracto)
import { Body, Controller, Get, Param, Patch } from '@nestjs/common';
import { CheckPermissions } from '../auth/check-permissions.decorator';
import { readInvoicePRB, updateInvoicePRB } from '../auth/invoice.prb';

@Controller('invoices')
export class InvoicesController {
  @Get(':id')
  @CheckPermissions(readInvoicePRB)
  findOne(@Param('id') id: string) { /* ... */ }

  @Patch(':id')
  @CheckPermissions(updateInvoicePRB)
  update(@Param('id') id: string, @Body() dto: UpdateInvoiceDto) { /* ... */ }
}
```

```ts
// src/health/health.controller.ts
import { Controller, Get } from '@nestjs/common';
import { Public } from '../auth/check-permissions.decorator';

@Controller()
export class HealthController {
  @Get('healthz')
  @Public()
  health() {
    return { ok: true };
  }
}
```

### Backend + frontend con Next.js

Usa [`iron-session`](https://github.com/vvo/iron-session) para la cookie cifrada.

```ts
// src/lib/auth-service.ts
const AUTH_URL = process.env.AUTH_SERVICE_URL!.replace(/\/+$/, '');
const APPLICATION = process.env.BILLING_ADMIN_APPLICATION!;

export type LoginResult =
  | { status: 'ok'; token: string; expiresIn: number; user: { id?: string; email?: string } }
  | { status: '2fa' }
  | { status: 'invalid' };

export async function login(email: string, password: string, twoFaCode?: string): Promise<LoginResult> {
  const res = await fetch(`${AUTH_URL}/authentication/login`, {
    method: 'POST',
    headers: { 'content-type': 'application/json' },
    body: JSON.stringify({ email, password, application: APPLICATION, ...(twoFaCode ? { twoFaCode } : {}) }),
    signal: AbortSignal.timeout(5000),
    cache: 'no-store',
  });
  const body = await res.json().catch(() => ({}));

  // Usuario inexistente o contraseña incorrecta: mismo resultado.
  if (res.status === 400 && body.error === 'Invalid credentials') return { status: 'invalid' };
  // Cualquier otro error es de configuración: que se vea en los logs, no como credenciales malas.
  if (!res.ok) throw new Error(`login respondió HTTP ${res.status}`);

  // Respuesta: { data: { accessToken, expiresIn, user } | { twoFactorAuth: true }, success: true }
  const data = body.data ?? body;
  if (data.twoFactorAuth) return { status: '2fa' };
  return {
    status: 'ok',
    token: data.accessToken,
    expiresIn: Number(data.expiresIn), // segundos, viene como texto
    user: data.user ?? {},
  };
}
```

```ts
// src/lib/session.ts
import { getIronSession } from 'iron-session';
import { cookies } from 'next/headers';

export type SessionData = { token?: string; expiresAt?: number; userId?: string; email?: string };

export async function getSession() {
  return getIronSession<SessionData>(await cookies(), {
    password: process.env.SESSION_SECRET!,
    cookieName: 'billing-admin-session',
    ttl: 60 * 60 * 8,
    cookieOptions: { httpOnly: true, secure: true, sameSite: 'lax' },
  });
}
```

```ts
// src/app/api/auth/login/route.ts
import { checkPermission } from '@/auth/authz';
import { login } from '@/lib/auth-service';
import { getSession } from '@/lib/session';

const APP_LOGIN = { resource: 'revenue:billing-admin', action: 'login' };

export async function POST(req: Request) {
  const { email, password, code } = await req.json();
  const result = await login(email, password, code);

  if (result.status === '2fa') return Response.json({ twoFactorRequired: true });
  if (result.status === 'invalid') {
    return Response.json({ error: 'Email o contraseña incorrectos' }, { status: 401 });
  }
  if (!(await checkPermission(result.token, APP_LOGIN))) {
    return Response.json({ error: 'No tienes acceso a esta app' }, { status: 403 });
  }

  const session = await getSession();
  session.token = result.token;
  session.expiresAt = Date.now() + result.expiresIn * 1000;
  session.userId = result.user.id;
  session.email = result.user.email;
  await session.save();

  return Response.json({ ok: true }); // nunca el token
}
```

```ts
// src/auth/require-permission.ts: para cada route handler o server action
import { checkPermission, Permission, TokenRejectedError } from '@/auth/authz';
import { getSession } from '@/lib/session';

export class HttpError extends Error {
  constructor(readonly status: 401 | 403 | 503) {
    super(`HTTP ${status}`);
  }
}

export async function requirePermission(permission: Permission) {
  const session = await getSession();
  if (!session.token || !session.expiresAt || session.expiresAt < Date.now()) {
    session.destroy();
    throw new HttpError(401);
  }
  let can: boolean;
  try {
    can = await checkPermission(session.token, permission);
  } catch (error) {
    if (error instanceof TokenRejectedError) {
      session.destroy();
      throw new HttpError(401);
    }
    throw new HttpError(503);
  }
  if (!can) throw new HttpError(403);
  return session;
}
```

```ts
// src/app/api/invoices/[id]/route.ts (extracto)
export async function PATCH(req: Request, { params }: { params: Promise<{ id: string }> }) {
  try {
    await requirePermission({ resource: 'revenue:invoice', action: 'update' });
  } catch (error) {
    if (error instanceof HttpError) return new Response(null, { status: error.status });
    throw error;
  }
  // ...
}
```

El `middleware.ts` de Next.js puede redirigir a `/login` si no hay cookie, pero no reemplaza el
`requirePermission` de cada handler.

## 6. Qué nos tienes que pasar

Como todo pedido a tech-ops, entra por **Solicitudes de Accesos** (`/asks` en Slack, formulario
"Solicitud de Acceso"). Es una solicitud aparte de la de despliegue.

| Campo | Qué poner |
|---|---|
| Título | `<Nombre Apellido del responsable> - Auth <app>` |
| Tipo | `Alta` |
| Vigencia | `Permanente` |
| Sistema | `Auth Keirón` |
| Subsistema, módulo o recurso | `Login y permisos de <app>` |
| Nivel de acceso | `Otro` |
| Permisos específicos | `Registrar <app> en autenticación y crear sus roles y permisos` |
| Justificación | La ficha de abajo, completa |

Los demás campos (email, área, líder que aprueba, fecha) igual que en la guía de despliegue.

```markdown
Qué hace la app y quién la usa: <una o dos frases>

- Repo: Keiron-HealthTech/<repo>
- Forma: backend puro | backend + frontend (<framework>)
- Ambientes: staging y prod | solo prod
- Quién inicia sesión: <equipo interno | clientes | ...> ¿2FA obligatorio?: <sí/no>
- Quién llama a la API: <qué front o sistema; ¿necesita usuario de servicio?>
- Endpoints y permisos (propuesta): <tabla de la sección 3>
- Roles propuestos: <tabla de la sección 3>
- Usuarios iniciales por rol: <email → rol>
- ¿Datos personales o de salud detrás del login?: <sí/no, cuáles>
```

tech-ops evalúa la solicitud, ajusta los nombres si hace falta, registra la app, crea los roles,
carga las variables y te responde en la misma solicitud. Las cuentas que no existan se crean en
ese momento (no hay registro abierto).

**Después del alta**, cada vez que alguien necesite entrar a tu app o cambiar de rol, esa persona
(o su líder) envía una Solicitud de Acceso con Sistema `<app>`, el rol que necesita y para qué.
Las bajas también: cuando alguien deja de necesitar el acceso, se pide la baja. Así cada acceso
queda aprobado y registrado.

## 7. Verificación

1. Un usuario con rol entra y ve solo lo que su rol permite.
2. Un usuario sin el permiso `login` recibe `403` y no obtiene sesión.
3. Contraseña incorrecta y usuario inexistente muestran el mismo mensaje; un error de
   configuración queda en los logs como error.
4. Un request sin token, con token vencido o alterado recibe `401`.
5. Un endpoint sin permiso declarado responde `403`.
6. Con autorización caída, los endpoints responden `503` y no ejecutan nada.
7. El token no aparece en el navegador (ni en respuestas, ni en `localStorage`, ni en cookies
   legibles por JavaScript) ni en los logs.

## 8. Qué no hacer

- Crear una tabla de usuarios o contraseñas propia, o usar otro proveedor de login.
- Pedir o usar `JWT_SECRET`, o validar tokens por tu cuenta en vez de con `check-permissions`.
- Mandar el token al navegador o guardarlo en `localStorage`.
- Dejar endpoints sin permiso declarado, o dejar pasar requests si auth no responde.
- Decidir permisos en el código por el email, el dominio o una lista fija de personas.
- Mostrar un mensaje distinto para "usuario no existe" y "contraseña incorrecta".
- Registrar tokens, contraseñas o códigos 2FA en logs.
- Usar el identificador de aplicación, los roles o el usuario de servicio de otra app.
- Pedir acceso al repo o a las bases de datos de auth: todo se pide por solicitud.

## 9. Skill para agentes de IA

La skill [`skills/keiron-auth`](../skills/keiron-auth/SKILL.md) revisa tu repo contra esta guía,
implementa la forma que corresponda con los ejemplos de la sección 5 y redacta la solicitud. Para
instalarla en el repo de tu app:

```bash
mkdir -p .claude/skills/keiron-auth .agents/skills/keiron-auth
curl -fsSL https://raw.githubusercontent.com/Keiron-HealthTech/ReusableWorkflow/main/skills/keiron-auth/SKILL.md -o .claude/skills/keiron-auth/SKILL.md
cp .claude/skills/keiron-auth/SKILL.md .agents/skills/keiron-auth/SKILL.md
```

Luego pídele a tu agente algo como "agrega login con la auth de Keirón a esta app".
