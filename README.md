# Portal Entrenamiento

Plataforma web completa para gestión de capacitaciones y seguimiento de cursos.

## 🚀 Características

- ✅ Autenticación de usuarios (login/registro)
- 📚 Catálogo de cursos organizados por módulos
- 🎓 Seguimiento de progreso de cursos
- 🏅 Sistema de insignias por curso completado
- 👥 Panel de administración
- 📊 Estadísticas y reportes
- 🎨 Interfaz responsive y moderna
- 🔒 Seguridad: datos ficticios, sin credenciales reales

## 🛠️ Stack Tecnológico

### Backend
- **Node.js 18+**
- **Express.js** - Framework web
- **SQLite3** - Base de datos
- **JWT** - Autenticación
- **Bcryptjs** - Hash de contraseñas

### Frontend
- **Angular 16+**
- **TypeScript**
- **CSS3** - Diseño responsivo
- **RxJS** - Programación reactiva

### DevOps
- **Docker** - Containerización
- **Docker Compose** - Orquestación

## 📦 Instalación

### Opción 1: Con Docker (Recomendado)

```
docker-compose up -d
```

Accede a:
- Frontend: http://localhost:4200
- Backend API: http://localhost:3000

### Opción 2: Instalación Local

#### Backend

```
cd backend
npm install
npm run db:init
npm run dev
```

Backend corre en http://localhost:3000

#### Frontend

```
cd frontend
npm install
npm start
```

Frontend corre en http://localhost:4200

## 🔐 Credenciales de Prueba

**Usuario Regular:**
- Usuario: `demo_user`
- Contraseña: `demo123`

**Usuario Admin:**
- Usuario: `admin`
- Contraseña: `admin123`
