# 💳 TaskBoard — Pasarela de Pagos

> Proyecto integrador de **Integración de Sistemas (CE-ISC019)** — construido con el framework Laravel (rutas y controladores).

![Laravel](https://img.shields.io/badge/Laravel-11.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.2+-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Composer](https://img.shields.io/badge/Composer-2.x-885630?style=for-the-badge&logo=composer&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

---

## 📖 Descripción

**TaskBoard** es una **pasarela de pagos** desarrollada con **Laravel**, como proyecto integrador de la **Semana 5** de la materia Integración de Sistemas en la **Universidad Pedagógica de El Salvador "Dr. Luis Alonso Aparicio"**.

Es una plataforma que permite a comercios afiliados recibir pagos de sus clientes y dar seguimiento a cada transacción hasta que el dinero es liquidado. El proyecto pone en práctica tres pilares del desarrollo web con Laravel:

- 🛣️ **Enrutamiento (routing)** — conectar direcciones URL con acciones de la aplicación.
- 🎯 **Rutas avanzadas** — parámetros opcionales, restricciones con `where()`, rutas con nombre y grupos.
- 🎛️ **Controladores** — separar la lógica de negocio del archivo de rutas para un código mantenible.

---

## ✨ Características

- ✅ Rutas web que devuelven texto plano, arreglos (JSON) y vistas.
- ✅ Parámetros de ruta obligatorios (`{id}`) y opcionales (`{categoria?}`) con valor por defecto.
- ✅ Restricción de formato con `where('id', '[0-9]+')` — solo acepta valores numéricos.
- ✅ Rutas con nombre (`->name()`) y grupos con prefijo (`Route::prefix()->group()`).
- ✅ Controladores generados con Artisan para cada entidad del sistema.
- ✅ Modelo de datos de una pasarela de pagos: Comercio, Transacción y Evento de transacción.

---

## 🛠️ Tecnologías

| Herramienta | Uso |
|---|---|
| **Laravel 11.x** | Framework principal |
| **PHP 8.2+** | Lenguaje base |
| **Composer** | Gestión de dependencias |
| **Artisan** | CLI para generar código y servir la app |

---

## 📋 Requisitos

- PHP **8.2** o superior
- **Composer** instalado
- Editor de código (recomendado: Visual Studio Code)

---

## ⚙️ Instalación

1. **Clona el repositorio:**
   ```bash
   git clone https://github.com/H3CT0R503/NOMBRE-DEL-REPO.git
   cd NOMBRE-DEL-REPO
   ```

2. **Instala las dependencias** (esto regenera la carpeta `vendor/`):
   ```bash
   composer install
   ```

3. **Configura el entorno y genera la clave de la aplicación:**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. **Levanta el servidor de desarrollo:**
   ```bash
   php artisan serve
   ```
   Abre en el navegador: `http://127.0.0.1:8000`

---

## 🕹️ Uso

Con el servidor corriendo (`php artisan serve`), visita las siguientes rutas en el navegador:

| Ruta | Acción |
|---|---|
| `/taskboard` | Mensaje de bienvenida |
| `/acerca-de` | Qué es TaskBoard (texto) |
| `/contacto` | Nombre y correo del autor (texto) |
| `/comercios` | Lista de comercios afiliados (JSON) |
| `/estados` | Los 5 estados de una transacción (JSON) |
| `/transaccion/demo` | Transacción de ejemplo (JSON) |
| `/comercio/{id}` | Detalle de un comercio (solo IDs numéricos) |
| `/transacciones` | Lista de transacciones (controlador) |
| `/eventos-transaccion` | Eventos de una transacción (controlador) |

Comandos útiles de Artisan:

```bash
php artisan serve                            # Levanta el servidor de desarrollo
