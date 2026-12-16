# Mi Salud

Aplicación web responsive para gestionar información personal de salud: citas médicas, medicamentos, mediciones, notificaciones y perfiles familiares.

## Funciones principales

- Registro e inicio de sesión con Supabase Auth.
- Administración de citas médicas y medicamentos.
- Registro de mediciones y tomas de medicamentos.
- Gestión de perfiles familiares.
- Preferencias de accesibilidad.
- Eliminación de cuenta y datos asociados desde una ruta de servidor.

## Tecnologías

| Área | Tecnología |
|---|---|
| Framework | Next.js 14 y React |
| Lenguaje | TypeScript |
| Datos y autenticación | Supabase, PostgreSQL y RLS |
| Estilos | CSS |
| Despliegue | Vercel |

## Configuración

Crea un proyecto Supabase y ejecuta `supabase/schema.sql`. Después configura las variables requeridas en `.env.local`:

```text
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
```

La clave de servicio solo debe utilizarse en código del servidor.

## Ejecución local

```bash
npm install
cp .env.example .env.local
npm run dev
```

## Seguridad

El esquema habilita RLS para las tablas de datos personales. No confirmes desde este repositorio que las políticas de un proyecto Supabase real estén desplegadas o sean correctas sin acceso al proyecto.

## Estado

Proyecto en desarrollo. La integración con Google Calendar se documenta como demostración y no se identifica como una integración OAuth completa.

## Autoría

Iván Rodríguez
