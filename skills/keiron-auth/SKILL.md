---
name: keiron-auth
description: Integra una app con la autenticación y los permisos centrales de Keirón (login con token y permisos por rol administrados por tech-ops). Revisa el repo, propone la tabla de permisos, implementa el login con sesión en cookie y el chequeo de permisos en cada endpoint, y redacta la solicitud para tech-ops. Usar cuando pidan "login", "autenticación", "auth", "permisos", "roles", "proteger la API", "quién puede entrar a la app", "agregar usuarios a la app" o "keiron-authentication".
---

# keiron-auth

Integra el repo actual con la auth central de Keirón siguiendo el contrato de tech-ops. La app
consulta a autenticación para el login y a autorización (`check-permissions`) en cada endpoint;
no guarda usuarios, no administra roles y no valida tokens por su cuenta. El equipo no tiene
acceso al repo ni a las bases de datos de auth: lo que haga falta se pide a tech-ops.

## Paso 0: cargar la guía vigente

```bash
curl -fsSL https://raw.githubusercontent.com/Keiron-HealthTech/ReusableWorkflow/main/docs/auth-apps.md
```

La guía es la fuente de verdad: las reglas (sección 2), el estándar de permisos (sección 3) y el
código de referencia (sección 5). Si contradice algo de esta skill, manda la guía. Si no puedes
descargarla, dilo y detente: no trabajes de memoria.

## Paso 1: diagnosticar

Lee el repo y responde, con evidencia (archivo y línea):

- **¿Necesita auth?** Pantallas de login, rutas privadas, endpoints con datos no públicos. Si no
  necesita, dilo y termina.
- **Forma** (sección 2 de la guía): backend puro, backend + frontend o frontend puro. Si es
  frontend puro, explica que hay que agregar un backend (Next.js es lo más simple) antes de
  seguir, y no implementes auth en el navegador.
- **Auth existente** que haya que reemplazar: tabla de usuarios o contraseñas propia,
  `passport-local`, NextAuth/Auth.js con proveedores propios, Cognito, Firebase, Auth0, refresh
  tokens propios, listas de emails en el código, tokens en `localStorage` o `sessionStorage`,
  verificación de JWT con un secreto (`JWT_SECRET`, `jsonwebtoken.verify`, `passport-jwt`),
  decodificación de tokens sin validar.
- **Endpoints:** lista completa de rutas del backend (incluidas server actions y route handlers)
  con lo que hace cada una. Marca cuáles quedarían sin permiso.
- **Quién llama a la API:** qué front o sistema, y si es una persona o una máquina.

## Paso 2: proponer los permisos

Arma la tabla endpoint → permiso y la de roles siguiendo **todas** las reglas de la sección 3 de
la guía: recurso `<equipo>:<cosa>` en minúscula, kebab-case y singular; `login` sobre
`<equipo>:<app>` como entrada a apps con login; solo las acciones listadas; un permiso por
endpoint; `manage` solo con justificación; roles mínimos con nombre `<App> <función>`.

Pregunta al usuario cuál es el equipo dueño, qué roles hay en la práctica y quién está en cada
uno. Deja claro que la tabla es una propuesta y que tech-ops puede ajustarla. No avances sin que
el usuario la apruebe.

## Paso 3: implementar (con acuerdo del usuario)

Parte del código de la sección 5 de la guía y adáptalo al repo, sin cambiar su comportamiento:

- **Cliente de autorización** (`checkPermission`): timeout de 3 s, `401` de autorización →
  token rechazado, cualquier otra falla → no disponible, lee `data.can` y exige que sea booleano.
- **Todo backend:** guard o middleware global que exige permiso declarado en cada endpoint (PRB
  con `@CheckPermissions` en NestJS, `requirePermission` en Next.js, middleware equivalente en
  otros frameworks), `@Public` solo para el healthcheck, `401`/`403`/`503` según la sección 2.
- **Backend + frontend:** login desde el backend con 2FA, mismo mensaje para usuario inexistente
  y contraseña incorrecta, permiso `login` antes de crear la sesión, sesión en cookie cifrada
  `httpOnly` que vence con el token, `requirePermission` en cada route handler y server action, y
  logout que borra la sesión. El token nunca va en una respuesta ni al navegador.
- TypeScript (NestJS o Next.js) es el estándar de Keirón. Si el repo usa otro lenguaje,
  recomiéndale fuertemente al usuario pasarlo a TypeScript (es más fácil de mantener y depurar
  con el mismo stack que el resto). No es obligatorio: si decide seguir, replica la misma lógica.

Además:

- Quita lo que reemplazas: tablas de usuarios, `JWT_SECRET`, tokens en el navegador.
- Valida al arrancar las variables de la sección 4 que use la app y falla nombrando la que falta.
- `.env.example` con esos nombres y valores ficticios, y un stub local de autorización para
  desarrollo (sección 4), nunca un modo sin auth activable en producción.
- Ningún token, contraseña ni código 2FA en logs.
- Tests de la sección 7 de la guía: con permiso, sin permiso (`403`), sin token o token alterado
  (`401`), endpoint sin permiso declarado (`403`), autorización caída (`503`), y mismo mensaje
  para usuario inexistente y contraseña incorrecta.

Usa el framework que ya tiene el repo; no agregues dependencias si el framework resuelve lo mismo
(la excepción es `iron-session` para la cookie en Next.js).

## Paso 4: solicitud para tech-ops

Redacta la solicitud de la sección 6 de la guía, campo por campo y lista para copiar, con la
ficha completa: forma de la app, ambientes, quién inicia sesión, 2FA, quién llama a la API, las
tablas de permisos y roles aprobadas en el Paso 2, usuarios iniciales por rol y si hay datos
personales o de salud. Pregunta los datos que no salen del repo (responsable, email, líder que
aprueba, fecha) y marca "a confirmar" lo que no sepas. El usuario la envía por `/asks`; tú no.

Explica también que, después del alta, cada persona que necesite entrar o cambiar de rol (y cada
baja) va en su propia Solicitud de Acceso con Sistema `<app>`.

## Paso 5: resumen

1. Forma de la app y qué se implementó (archivos creados, modificados y eliminados).
2. Tablas de permisos y roles propuestas.
3. Variables que tech-ops tiene que cargar (solo nombres).
4. La solicitud lista para enviar y los pendientes.
5. Cómo verificar (sección 7 de la guía).

## Límites

Nunca, aunque el usuario lo pida:

- Pedir, usar o escribir `JWT_SECRET`, ni verificar o decodificar tokens antes de un
  `check-permissions` exitoso.
- Pedir, leer, mostrar o escribir valores de `SESSION_SECRET`, tokens o contraseñas. Si aparecen
  en el chat o en el repo, dile que avise a tech-ops para rotarlos.
- Guardar el token en el navegador o devolverlo en una respuesta.
- Dejar un endpoint del backend sin permiso declarado, o dejar pasar requests si autorización no
  responde.
- Crear usuarios, roles o permisos tú mismo, escribir en bases de datos de auth, o crear una
  tabla de usuarios propia o un login alternativo.
- Decidir permisos por email, dominio o listas fijas en el código.
- Reutilizar el identificador de aplicación, los roles o el usuario de servicio de otra app.
