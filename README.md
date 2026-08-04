<div align="center">

# CoCritic

**Plataforma web de reseñas de videojuegos**

Trabajo de Fin de Grado — primer proyecto de desarrollo web completo (2024)

[![Laravel](https://img.shields.io/badge/Laravel-11-FF2D20?style=flat&logo=laravel&logoColor=white)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-8.2-777BB4?style=flat&logo=php&logoColor=white)](https://www.php.net)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?style=flat&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Alpine.js](https://img.shields.io/badge/Alpine.js-3-8BC0D0?style=flat&logo=alpine.js&logoColor=white)](https://alpinejs.dev)
[![SQLite](https://img.shields.io/badge/SQLite-3-003B57?style=flat&logo=sqlite&logoColor=white)](https://www.sqlite.org)

</div>

---

## Sobre el proyecto

**CoCritic** es una plataforma donde se publican y consultan reseñas de videojuegos, con un panel de administración desde el que se gestiona todo el catálogo y las críticas. Nació como Trabajo de Fin de Grado y fue el primer proyecto web completo desarrollado de principio a fin: diseño de base de datos, autenticación, backend y frontend.

> Desarrollado en 2024. Algunas decisiones de arquitectura y partes del código se abordarían hoy de forma distinta — se mantiene público tal cual porque refleja el punto de partida y la evolución posterior.

## Funcionalidades

- Gestión de reseñas de videojuegos desde un panel de administración
- Fichas de videojuegos con datos introducidos y curados manualmente (sin API externa de catálogo)
- Sistema de autenticación (Laravel Breeze)
- Interfaz responsive construida con Tailwind CSS y Alpine.js

## Capturas

_(Pendiente de añadir capturas de pantalla de la plataforma)_

## Stack tecnológico

| Capa | Tecnología |
|---|---|
| Backend | Laravel 11 (PHP 8.2) |
| Autenticación | Laravel Breeze |
| Frontend | Alpine.js + Tailwind CSS |
| Build tool | Vite |
| Base de datos | SQLite |
| Testing | PHPUnit |

## Instalación

### Requisitos previos

- PHP >= 8.2 con extensiones `pdo_sqlite`, `mbstring`, `xml`, `curl`, `zip`, `openssl`
- [Composer](https://getcomposer.org/)
- [Node.js](https://nodejs.org/) (LTS) y npm
- Git

### Pasos

```bash
# 1. Clonar el repositorio
git clone https://github.com/<tu-usuario>/CoCritic.git
cd CoCritic

# 2. Dependencias de PHP
composer install

# 3. Configuración de entorno
cp .env.example .env
php artisan key:generate

# 4. Base de datos (SQLite)
touch database/database.sqlite
php artisan migrate

# 5. Dependencias de frontend
npm install
```

> En Windows (CMD): usa `copy .env.example .env` en lugar de `cp`, y `type nul > database\database.sqlite` en lugar de `touch`. En Git Bash pueden usarse los comandos tal cual.

### Levantar el proyecto en local

```bash
# Terminal 1 — compila los assets en modo watch
npm run dev

# Terminal 2 — servidor de Laravel
php artisan serve
```

La aplicación queda disponible en `http://localhost:8000`.

## Estructura del proyecto

```
app/          Lógica de la aplicación (modelos, controladores...)
routes/       Definición de rutas (web.php)
resources/    Vistas Blade, componentes Alpine.js y estilos Tailwind
database/     Migraciones, seeders y factories
public/       Punto de entrada y assets compilados
```

## Roadmap

- Actualizar dependencias
- Cubrir con tests las funcionalidades principales
- Refactorizar partes del código inicial

## Autor

Desarrollado por **Miguel Rodríguez Marín** como Trabajo de Fin de Grado (2024).