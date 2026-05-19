# Veterinaria Oyanguren — Sistema de Gestión

Sistema web para la gestión de citas, pacientes e historial clínico de Veterinaria Oyanguren, con dos sedes: San Luis y Surquillo.

## Tecnologías

**Backend:** Python · FastAPI · SQLAlchemy (async) · Alembic · PostgreSQL (Supabase)  
**Frontend:** React 18 · Vite · Tailwind CSS v4  
**Auth:** JWT con roles (admin, recepcionista, veterinario)

## Módulos

- **Dashboard** — resumen del día con citas activas de todas las fechas
- **Citas** — creación, edición y cambio de estado (pendiente → confirmada → en atención → finalizada)
- **Clientes y Mascotas** — registro de clientes con sus mascotas
- **Historial Clínico** — entradas médicas por mascota (diagnóstico + tratamiento)
- **Emergencias** — cola de atención ordenada por prioridad (alta / media / baja)

## Estructura

```
veterinaria-oyanguren/
├── backend/
│   ├── app/
│   │   ├── auth/          # JWT y dependencias
│   │   ├── database/      # Engine y sesión async
│   │   ├── models/        # Modelos SQLAlchemy
│   │   ├── routers/       # Endpoints FastAPI
│   │   ├── schemas/       # Pydantic schemas
│   │   ├── services/      # Lógica de negocio
│   │   └── main.py
│   ├── migrations/        # Alembic
│   ├── seed.py            # Crea sedes y usuario admin
│   ├── seed_data.py       # Datos de prueba
│   └── requirements.txt
└── frontend/
    └── src/
        ├── api/           # Fetch API wrapper
        ├── components/    # Layout y componentes UI
        ├── context/       # AuthContext
        └── pages/         # Páginas de la app
```

## Instalación

### Requisitos previos

- Python 3.11+
- Node.js 18+
- Una base de datos PostgreSQL (se recomienda [Supabase](https://supabase.com) free tier)

### Backend

```bash
cd backend
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Linux/Mac

pip install -r requirements.txt

# Configura las variables de entorno
copy .env.example .env
# Edita .env con tu DATABASE_URL y SECRET_KEY

# Crea las tablas
alembic upgrade head

# Crea las sedes y el usuario admin (admin@veterinaria.pe / admin123)
python seed.py

# Datos de prueba (veterinarios, clientes, mascotas)
python seed_data.py

# Inicia el servidor
uvicorn app.main:app --reload
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Abrir [http://localhost:5173](http://localhost:5173)

## Credenciales de prueba

| Usuario | Contraseña | Rol |
|---|---|---|
| admin@veterinaria.pe | admin123 | Administrador |

## Variables de entorno

Ver `backend/.env.example`. La variable más importante es `DATABASE_URL`, que debe usar el **Session Pooler** de Supabase (compatible con IPv4):

```
postgresql+asyncpg://postgres.[project-ref]:[password]@aws-0-[region].pooler.supabase.com:5432/postgres
```

## Validaciones de negocio

- Las citas solo se pueden crear entre las 08:00 y las 20:00
- Un veterinario no puede tener dos citas en el mismo horario
- El veterinario asignado debe pertenecer a la misma sede que la cita
- Los roles limitan la visibilidad: admin ve ambas sedes, los demás solo la suya
