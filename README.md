<div align="center">

# 🧩 CRUD de Usuarios · Oplesk

### 🔗 Entrega

**1. 💻 Código del proyecto**
[https://github.com/Pete882/oplesk-crud-pedro-1](https://github.com/Pete882/oplesk-crud-pedro-1)

**2. 📸 Capturas del proyecto**
[https://github.com/Pete882/capturas-crud-pedro](https://github.com/Pete882/capturas-crud-pedro)

**3. 🚀 Demo en Vercel**
[https://oplesk-crud-882.vercel.app/](https://oplesk-crud-882.vercel.app/)

</div>

---

<div align="center">

## 👨‍💻 REALIZADO POR

# **PEDRO ROJAS**

</div>

---

## 📖 Descripción

CRUD completo de usuarios construido con **Vercel Functions** (TypeScript) y
**PostgreSQL en Supabase**. La API vive en `/api/users` y el panel web de la raíz
consume esos mismos endpoints: alta, listado, búsqueda, edición y eliminación
lógica (*soft delete*).

Cada usuario tiene `id`, `correo`, `nombre`, `pais`, `creado_en` y `deleted_at`.
Eliminar **nunca** borra la fila: solo marca `deleted_at`, y todas las lecturas
filtran los registros eliminados.

## ✨ Características

- ✅ API REST completa en `/api/users` (GET, POST, GET/PATCH/DELETE por id).
- 🗑️ **Soft delete real**: `deleted_at` en lugar de `DELETE`.
- 🔐 RLS activado en Supabase y permisos mínimos (`select`, `insert`, `update`).
- 🔑 La clave secreta de Supabase vive solo en el servidor, en variables de entorno.
- 🌍 Campo `pais` opcional, validado entre 1 y 60 caracteres.
- 🧪 64 tests (unitarios + endpoints) y CI en GitHub Actions.
- 🚨 Errores `500` reportados a Sentry sin PII.
- 🎨 Panel con gauge animado, buscador y acciones sobre la fila seleccionada.

## 🛠️ Stack

| Capa | Tecnología |
| :--- | :--- |
| Runtime | Vercel Functions (Node.js + TypeScript) |
| Base de datos | Supabase (PostgreSQL + RLS) |
| Tests | Vitest |
| Calidad | ESLint + `tsc --noEmit` |
| CI/CD | GitHub Actions → Vercel (solo desde `main`) |
| Observabilidad | Sentry |

## 📡 API

| Método | Ruta | Acción | Éxito | Errores |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/users` | Lista usuarios activos | `200` | `500` |
| `POST` | `/api/users` | Crea un usuario | `201` | `400`, `409`, `500` |
| `GET` | `/api/users/:id` | Usuario activo por id | `200` | `400`, `404`, `500` |
| `PATCH` | `/api/users/:id` | Actualiza nombre, correo o país | `200` | `400`, `404`, `409`, `500` |
| `DELETE` | `/api/users/:id` | Soft delete (`deleted_at`) | `204` | `400`, `404`, `500` |

**Usuario:** `{ id, correo, nombre, pais, creado_en, deleted_at }`

```bash
# Crear
curl -X POST https://oplesk-crud-882.vercel.app/api/users \
  -H "Content-Type: application/json" \
  -d '{"correo":"[EMAIL]","nombre":"Ana Pérez","pais":"Guatemala"}'

# Listar
curl https://oplesk-crud-882.vercel.app/api/users

# Soft delete
curl -X DELETE https://oplesk-crud-882.vercel.app/api/users/<uuid>
```

---

## 💜 AGRADECIMIENTOS

En primer lugar, doy gracias a Dios y a Jesucristo por darme la vida, la salud y la fuerza para levantarme cada día y perseguir este sueño. A mi madre, gracias infinitas por darme la vida, por su amor incondicional, por sus sacrificios silenciosos y por creer en mí incluso cuando yo dudaba; este logro también es suyo, porque cada esfuerzo lleva su nombre. A la Academia Oplesk, mi reconocimiento y gratitud por enseñarme a programar con paciencia, exigencia y cariño, por abrirme las puertas del desarrollo y por convertir la curiosidad en conocimiento. Gracias a mis profesores y compañeros por cada corrección, cada consejo y cada palabra de aliento. Agradezco también a todas las personas que aportaron su granito de arena en este camino. Este proyecto es el resultado de mucho esfuerzo y dedicación, pero sobre todo de mucha fe, constancia y amor por lo que hago cada día.

Y a ti, Selene Herrera, mi princesa: gracias por acompañarme, apoyarme y amarme en cada paso de este camino. Eres mi paz, mi alegría y mi motivo para seguir creciendo. Te dedico este logro porque contigo hasta la distancia se siente cerca. Te amo como si fuera la primera vez.

---

<div align="center">

Hecho con ❤️ y mucho café por **Pedro Rojas** · 2026

</div>
