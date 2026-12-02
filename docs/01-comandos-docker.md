# Iniciar el entorno de desarrollo
docker compose up -d --build

# Comprobar contenedores
docker compose ps

# Entrar al contenedor de desarrollo
docker compose exec dev bash

# Dentro de un entorno Linux con .NET 10, comprobar
dotnet --version

# Elimina los volumenes de PostgreSQL 
docker compose down -v

# Baja los contenedores
docker compose down

# 
docker compose build dev

# 
docker compse up -d
