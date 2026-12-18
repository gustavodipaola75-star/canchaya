# CanchaYa

CanchaYa es una plataforma ficticia diseñada para facilitar la reserva de canchas de fútbol 5 en Mendoza.

Proyecto de **Zonda Bytes** para Práctica Profesionalizante I — Tecnicatura Superior en
Desarrollo de Software, Instituto Superior Manuel Belgrano, 2026.

## Descripción del Proyecto
Este proyecto fue desarrollado como parte de la práctica profesional para facilitar a los usuarios la búsqueda de complejos deportivos, la consulta de horarios disponibles y la reserva de turnos de manera ágil y sencilla.

En el primer parcial fue un prototipo estático (HTML, CSS y JS), que quedó guardado en el
tag [`parcial-1`](https://github.com/gustavodipaola75-star/canchaya/tree/parcial-1). En el segundo parcial el sitio pasa a ser servido
por un servidor web Flask con base de datos.

## Estado del despliegue

Actualmente el proyecto **se ejecuta en local** (ver [Cómo se ejecuta](#cómo-se-ejecuta)).
Está **preparado para desplegarse** en un servicio de hosting como Render, usando `gunicorn`
como servidor de producción (ya incluido en `requirements.txt`). Las notas de producción de
este documento (variables de entorno del servicio, Redis, proxy) describen ese escenario;
las pruebas de la sección [Pruebas realizadas](#pruebas-realizadas) se hicieron en local.

## Funcionalidades principales
- **Inicio:** Sección destacada con llamado a la acción.
- **Reservas:** Formulario interactivo para gestionar turnos.
- **Complejos:** Listado con buscador, filtros por zona y precio, orden por precio y búsqueda por voz (característica inteligente).
- **Cuentas y Mis reservas:** Registro, inicio de sesión y gestión de las reservas propias.
- **Nosotros:** Información sobre el equipo de desarrollo.
- **Diseño Responsive:** Adaptabilidad a dispositivos móviles con menú de navegación colapsable.
- **Seguridad:** Protección contra CSRF, XSS, clickjacking y fuerza bruta (ver la sección [Seguridad](#seguridad)).

## Equipo de Desarrollo
- Federico Cabrera (Frontend / HTML)
- Leandro Licata (Frontend / Formularios)
- Gonzalo Tapia (Contenido / UX)
- Gustavo Di Paola (Documentación / Git)

## Tecnologías Utilizadas
- HTML5 con plantillas Jinja
- CSS3 (con CSS Grid, Flexbox y Variables CSS)
- JavaScript (buscador con filtros y búsqueda por voz, menú hamburguesa y conexión del formulario con la API)
- Python 3.10+ con Flask (servidor web)
- peewee (ORM), flask-wtf y flask-limiter (seguridad), listados en `requirements.txt`
- gunicorn (servidor para producción, incluido en las dependencias)
- Redis (opcional, en producción): guarda los contadores del límite de intentos fuera de la app

## Estructura

```
app.py            # Servidor Flask: rutas de las páginas
modelos.py        # Base de datos (peewee + SQLite) y lógica de horarios
api.py            # API JSON bajo /api (complejos, disponibilidad, reservas)
seguridad.py      # Medidas de seguridad: CSRF, cabeceras, límite de intentos
cuentas.py        # Registro, login y logout
mis_reservas.py   # Ver, editar y cancelar las reservas propias
templates/        # Plantillas Jinja (base.html + una por página)
static/css/       # Estilos
static/js/        # Lógica de cliente
static/assets/    # Imágenes
requirements.txt  # Dependencias de Python
.env.example      # Variables de entorno de ejemplo (copiar como .env)
```

## Cómo se ejecuta

Las dependencias se instalan en un entorno virtual dentro del proyecto (la carpeta `.venv`
está en el `.gitignore`). En PowerShell, desde la carpeta del proyecto:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python app.py
```

El sitio queda en `http://localhost:5000`. La primera vez se crea sola la base `canchaya.db`
con los complejos de ejemplo; para empezar de cero, alcanza con borrarla. Ya no se abre con Live Server: las páginas son
plantillas Jinja y solo se ven bien servidas por Flask.

### Variables de entorno

Ninguna es obligatoria para correr el proyecto en local.

| Variable | Para qué sirve | Si no está |
|---|---|---|
| `SECRET_KEY` | Firma las sesiones y los tokens CSRF | Se genera una al azar en cada arranque |
| `REDIS_URL` | Dirección de Redis donde el limiter guarda los contadores (ej. `rediss://default:CONTRASEÑA@host:6379`) | Los contadores quedan en la memoria de la app |

En producción (por ejemplo, en un servicio como Render) se cargan desde la configuración de
variables de entorno del servicio (en Render, la sección **Environment**). Nunca se escriben
en el código ni se suben al repo, porque contienen contraseñas.

Para usarlas en local, copiá `.env.example` como `.env` y completá los valores. `app.py` lo
carga al arrancar con `python-dotenv`. El `.env` está en el `.gitignore`: nunca se sube.

## Seguridad

Todas las medidas están en `seguridad.py`, que se activa con una sola llamada,
`iniciar_seguridad(app)`, desde `app.py` (después de definir la `SECRET_KEY`). Los objetos
`csrf` y `limiter` quedan disponibles para importar desde otros archivos
(`from seguridad import limiter`).

| Medida | Protege contra | Cómo está implementada |
|---|---|---|
| Tokens CSRF | Formularios o pedidos falsos enviados desde otro sitio | `flask-wtf` (`CSRFProtect`). Los formularios llevan el campo oculto `csrf_token` y `reservar.js` envía el token en la cabecera `X-CSRFToken` |
| Content-Security-Policy | XSS (ejecución de scripts inyectados) | Solo se permiten scripts y estilos del propio sitio, más Google Fonts para tipografías |
| `X-Frame-Options: DENY` y `frame-ancestors 'none'` | Clickjacking (el sitio dentro de un iframe ajeno) | Cabeceras agregadas a todas las respuestas |
| Otras cabeceras | Sniffing de contenido y filtrado de datos | `X-Content-Type-Options: nosniff`, `Referrer-Policy: same-origin`, `Permissions-Policy` (solo se permite el micrófono, para la búsqueda por voz) |
| Límite de intentos | Fuerza bruta en login, registro y reservas | `flask-limiter`, con un límite por IP en cada ruta sensible. En producción los contadores se guardan en Redis |
| Cookie de sesión | Robo o uso indebido de la sesión | `HttpOnly`, `SameSite=Lax` y `Secure` (pensado para producción con https) |
| Escape de plantillas | XSS por datos del usuario | Jinja escapa automáticamente el texto que se muestra en las páginas |
| `SECRET_KEY` | Falsificación de sesiones y tokens | Se carga como variable de entorno del servicio en producción o desde el `.env` en local; si no está, se genera una al azar |

### Límites de intentos

Se aplican con `@limiter.limit(...)` debajo del decorador de cada ruta:

| Ruta | Límite |
|---|---|
| `POST /login` | 5 por minuto |
| `POST /registro` | 3 por minuto |
| `POST /api/reservas` | 10 por minuto |

Al superar el límite, las rutas de /api responden con un error 429 en JSON. En el resto de las páginas (/login y /registro) el sitio vuelve a la página anterior y muestra el mensaje “Demasiados intentos, esperá un minuto”. El límite se cuenta por IP y solo en los pedidos POST, así que mirar o recargar el formulario no gasta intentos.

**Dónde se guardan los contadores.** Si existe la variable `REDIS_URL`, el limiter guarda
cuántos intentos lleva cada IP en Redis; si no, en la memoria de la app. Redis resuelve dos
problemas de guardarlos en memoria en un servidor real:

- **Reinicios:** un servicio de hosting como Render reinicia la app en cada deploy. Con memoria, los contadores se borraban
  y un atacante bloqueado recuperaba sus intentos. En Redis siguen ahí.
- **Varios procesos:** gunicorn puede atender con varios procesos a la vez, y con memoria cada
  uno llevaba su propia cuenta. Con Redis todos comparten el mismo contador, así que el límite
  de 5 es realmente 5.

Si Redis deja de responder, el limiter sigue funcionando en memoria
(`in_memory_fallback_enabled=True`) en vez de romper el sitio.

### Errores de seguridad

- **Token CSRF inválido o ausente:** respuesta 400. En `/api` devuelve JSON con el motivo
  del error; en las demás páginas muestra un mensaje y vuelve a la página anterior.
- **Proxy en producción:** en servicios como Render los pedidos llegan a través de un proxy, y `ProxyFix` hace que el límite de
  intentos se aplique a la IP real de cada usuario y no a todos juntos.

### Pruebas realizadas

Todas las pruebas se hicieron en local.

| Medida | Prueba | Resultado |
|---|---|---|
| Cabeceras | `curl.exe -I http://localhost:5000/` | Aparecen las cinco cabeceras de seguridad |
| CSP | Revisión de la consola (F12) en todas las páginas, con y sin sesión | Sin errores de Content Security Policy |
| Clickjacking | Un `.html` suelto con `<iframe src="http://localhost:5000">` | El navegador se niega a mostrar el sitio |
| CSRF | Cambiar el `csrf_token` del login y borrar el `<meta name="csrf-token">` en `/reservar` | Mensaje de error en ambos casos |
| Fuerza bruta | 6 logins fallidos seguidos en /login | Los primeros 5 muestran “Email o contraseña incorrectos” y el 6º muestra “Demasiados intentos, esperá un minuto” |
| Fuerza bruta | 4 registros inválidos seguidos en /registro | Los primeros 3 muestran “Las contraseñas no coinciden” y el 4º muestra el mensaje de bloqueo |
| XSS | Registrarse con el nombre `<script>alert(1)</script>` | Se muestra como texto, sin ejecutarse |
| Sesiones | Reservar y verla en Mis reservas; salir y entrar a `/mis-reservas` | Pide iniciar sesión |
| Búsqueda por voz | Usar el micrófono con la cabecera `Permissions-Policy` activa | Sigue funcionando |
| Limiter en Redis | 6 logins fallidos con `REDIS_URL` cargada y revisión del Data Browser de Upstash | Aparece la clave `LIMITS:LIMITER/127.0.0.1/cuentas.login/5/1/minute` con el contador y el tiempo que falta para liberarse |
| Limiter en Redis | Bloquearse, reiniciar el servidor y volver a intentar antes del minuto | Sigue bloqueado: el contador no se pierde al reiniciar |
