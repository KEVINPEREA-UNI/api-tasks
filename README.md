# API de Gestion de Tareas

API REST completa construida con Express.js 5, TypeScript y Supabase.

## Tecnologias

- Express.js 5.2.x
- TypeScript 5.x (strict mode)
- Supabase (PostgreSQL + Auth)
- Zod (validacion)
- Jest + Supertest (testing)
- Docker

## Requisitos

- Node.js 18 o superior
- Cuenta en Supabase

## Instalacion

1. Clona el repositorio:
git clone https://github.com/KEVINPEREA-UNI/api-tasks.git
cd api-tasks

2. Instala las dependencias:
npm install

3. Copia el archivo de variables de entorno:
cp .env.example .env

4. Completa el archivo .env con tus credenciales de Supabase

5. Ejecuta el SQL de la carpeta para crear la tabla tasks en Supabase

## Uso

Modo desarrollo:
npm run dev

Modo produccion:
npm run build
npm start

Ejecutar tests:
npm test

## Endpoints

| Metodo | Ruta | Descripcion | Auth |
|--------|------|-------------|------|
| POST | /api/v1/auth/register | Registrar usuario | No |
| POST | /api/v1/auth/login | Login, retorna JWT | No |
| GET | /api/v1/tasks | Listar tareas | Si |
| GET | /api/v1/tasks/:id | Obtener tarea | Si |
| POST | /api/v1/tasks | Crear tarea | Si |
| PATCH | /api/v1/tasks/:id | Actualizar tarea | Si |
| DELETE | /api/v1/tasks/:id | Eliminar tarea | Si |
| GET | /health | Health check | No |

## Variables de entorno

NODE_ENV=development
PORT=3000
SUPABASE_URL=tu_url
SUPABASE_ANON_KEY=tu_anon_key
SUPABASE_SERVICE_KEY=tu_service_key
ALLOWED_ORIGINS=http://localhost:3000