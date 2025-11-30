# Adoptar - Plataforma de Adopción de Mascotas

## Descripción
Aplicación web para facilitar la adopción de mascotas, conectando refugios con posibles adoptantes.

## Stack Tecnológico
- **Frontend**: Next.js 14 con TypeScript
- **Backend**: Nest.js con TypeScript
- **Base de Datos**: PostgreSQL
- **Sistema Operativo**: Ubuntu

## Estructura del Proyecto
```
adoptar/
├── frontend/          # Aplicación Next.js
├── backend/           # API Nest.js
├── docs/              # Documentación
├── .gitignore
└── README.md
```

## Instalación y Desarrollo

### Prerrequisitos
- Node.js 18+
- PostgreSQL 14+
- Git

### Instalación
```bash
# Clonar repositorio
git clone https://github.com/federicofresco14/adoptar.git
cd adoptar

# Instalar dependencias
npm run install:all
```

### Desarrollo
```bash
# Ejecutar frontend y backend simultáneamente
npm run dev

# O ejecutar por separado
npm run dev:frontend  # http://localhost:3000
npm run dev:backend   # http://localhost:3001
```

## Configuración de Base de Datos
1. Instalar PostgreSQL
2. Crear base de datos 'adoptar'
3. Configurar variables de entorno (ver .env.example)

## Scripts Disponibles
- `npm run dev` - Ejecuta frontend y backend en desarrollo
- `npm run build:frontend` - Build de producción frontend
- `npm run build:backend` - Build de producción backend

## Contribución
1. Fork el proyecto
2. Crear feature branch (`git checkout -b feature/nueva-caracteristica`)
3. Commit cambios (`git commit -m 'Agrega nueva característica'`)
4. Push al branch (`git push origin feature/nueva-caracteristica`)
5. Abrir Pull Request
