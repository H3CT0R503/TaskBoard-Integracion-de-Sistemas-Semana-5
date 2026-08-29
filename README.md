
---

## ⚙️ Instalación

1. **Clona el repositorio:**
   ```bash
   git clone https://github.com/H3CT0R503/NOMBRE-DEL-REPO.git
   cd NOMBRE-DEL-REPO
   ```

2. **Instala las dependencias:**
   ```bash
   composer install
   ```

3. **Crea el archivo de entorno y genera la clave de la app:**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. **Levanta el servidor de desarrollo:**
   ```bash
   php artisan serve
   ```

5. Abre en el navegador: **http://127.0.0.1:8000**

> 💡 Deja la terminal con `php artisan serve` abierta mientras pruebas; cerrarla detiene el servidor.

---

## 🗺️ Rutas disponibles

### Rutas informativas (Guía N.º 1)

| Método | URI | Respuesta |
|---|---|---|
| GET | `/taskboard` | Mensaje de bienvenida (texto) |
| GET | `/acerca-de` | Qué es TaskBoard (texto) |
| GET | `/contacto` | Nombre y correo del autor (texto) |
| GET | `/comercios` | Lista de comercios de ejemplo (JSON) |
| GET | `/estados` | Los 5 estados de una transacción (JSON) |
| GET | `/transaccion/demo` | Transacción de ejemplo (JSON) |
| GET | `/comercio/{nombre}` | Bienvenida con parámetro dinámico |

### Rutas con controladores (Guía N.º 2)

| Método | URI | Controlador → Método | Nombre |
|---|---|---|---|
| GET | `/comercios` | `ComercioController@index` | `comercios.index` |
| GET | `/comercio/{id}` | `ComercioController@show` | `comercios.show` |
| GET | `/transacciones` | `TransaccionController@index` | — |
| GET | `/eventos-transaccion` | `EventoTransaccionController@index` | — |

> El parámetro `{id}` está restringido a números con `->where('id', '[0-9]+')`. Visitar `/comercio/abc` devuelve un **404**.

---

## 🕹️ Comandos útiles de Artisan

```bash
php artisan serve                          # Levanta el servidor de desarrollo
php artisan make:controller NombreController  # Crea un controlador
php artisan route:list                     # Lista todas las rutas registradas
```

---

## 📂 Estructura principal

```text
taskboard/
├── app/
│   └── Http/
│       └── Controllers/     # ComercioController, TransaccionController, EventoTransaccionController
├── routes/
│   └── web.php              # Definición de todas las rutas web
├── resources/views/         # Vistas Blade (welcome, etc.)
├── config/                  # Configuración del proyecto
├── public/                  # Punto de entrada (index.php)
└── vendor/                  # Dependencias (generado por Composer, no se sube a Git)
```

---

## 🧠 Conceptos aplicados

- **Ciclo de vida de una petición HTTP:** navegador → `public/index.php` → router (`web.php`) → closure/controlador → respuesta.
- **Enrutamiento:** rutas GET que devuelven texto, arreglos (JSON) o vistas.
- **Parámetros de ruta:** obligatorios `{id}` y opcionales `{categoria?}` con valor por defecto.
- **Restricciones con `where()`:** validación de formato mediante expresiones regulares.
- **Rutas con nombre y grupos:** `->name()` y `Route::prefix()->group()` para organizar.
- **Controladores:** separar la lógica de negocio del archivo de rutas para un código mantenible.

---

## 👤 Autor

**Hector Interiano** <br>
📚 Integración de Sistemas · Ciclo 02-2026 <br>
🎓 UPED "Dr. Luis Alonso Aparicio" · Docente: Ing. Oscar Contreras <br>

---

<p align="center">Hecho con 💙 y Laravel</p>
