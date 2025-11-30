# Configuración PostgreSQL

## Instalación en Ubuntu
```bash
sudo apt update
sudo apt install postgresql postgresql-contrib
```

## Crear Base de Datos
```bash
sudo -u postgres psql
CREATE DATABASE adoptar;
CREATE USER adoptar_user WITH PASSWORD 'password_seguro';
GRANT ALL PRIVILEGES ON DATABASE adoptar TO adoptar_user;
```

## Variables de Entorno
Crear archivo `backend/.env`:
```
DATABASE_URL=postgresql://adoptar_user:password_seguro@localhost:5432/adoptar
PORT=3001
NODE_ENV=development
```
