# 🏋️ Sistema de Administración de Gimnasio

![PHP](https://img.shields.io/badge/PHP-8.x-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.x-4479A1?logo=mysql&logoColor=white)
![Arquitectura](https://img.shields.io/badge/Arquitectura-MVC-orange)
![Licencia](https://img.shields.io/badge/Licencia-MIT-green)

Aplicación web para la gestión integral de un gimnasio: control de socios, planes de
membresía, suscripciones, asistencia, caja y gastos. Construida en **PHP** con un patrón
**MVC** propio y base de datos **MySQL** (acceso vía PDO).

## ✨ Características

- **Gestión de socios** — alta, edición y control del estado de los miembros.
- **Planes y suscripciones** — definición de planes de membresía y asignación/renovación de suscripciones por socio.
- **Control de asistencia** — registro de entradas de los socios al gimnasio.
- **Carnets con código QR** — generación de carnets de socio con QR (librería `phpqrcode`).
- **Comprobantes en PDF** — emisión de comprobantes/recibos en PDF (librería `FPDF`).
- **Caja y gastos** — registro de ingresos en caja y control de gastos.
- **Seguimiento de progreso** — registro de medidas corporales y rutinas de los socios.
- **Autenticación de usuarios** — login y gestión de usuarios con roles.
- **Configuración** — parámetros generales del sistema.

## 🛠️ Tecnologías

- **Backend:** PHP (patrón MVC sin framework)
- **Base de datos:** MySQL / MariaDB (PDO)
- **Librerías:** FPDF (PDF), phpqrcode (códigos QR)
- **Frontend:** HTML, CSS, JavaScript
- **Entorno de desarrollo:** Laragon / Apache con `mod_rewrite`

## 📋 Requisitos

- PHP 8.0 o superior
- MySQL 8.x o MariaDB
- Servidor web Apache con `mod_rewrite` habilitado (o [Laragon](https://laragon.org/))

## 🚀 Instalación y configuración

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/brylop/gym-system.git
   ```

2. **Crear e importar la base de datos**
   - Crea una base de datos llamada `gym_system`.
   - Importa el archivo [`bk_basededatos.sql`](bk_basededatos.sql).

3. **Configurar la conexión**
   - Edita [`app/config/Database.php`](app/config/Database.php) con tus credenciales de MySQL
     (por defecto está configurado para Laragon: usuario `root`, sin contraseña).

4. **Levantar el proyecto**
   - Coloca la carpeta en el directorio web de Laragon/Apache.
   - El `.htaccess` redirige automáticamente las peticiones a `public/`.
   - Accede desde el navegador a la URL del proyecto.

## 🔑 Credenciales de demostración

| Usuario          | Contraseña   |
|------------------|--------------|
| `admin@gym.com`  | `Xvito2013$` |

> Estas credenciales corresponden a los datos de ejemplo incluidos en `bk_basededatos.sql`.
> Cámbialas antes de cualquier uso real.

## 📂 Estructura del proyecto

```
gym-system/
├── app/
│   ├── config/        # Configuración de conexión a la BD (Database.php)
│   ├── controllers/   # Lógica de cada módulo (Socios, Planes, Caja, Asistencia...)
│   ├── lib/           # Librerías: fpdf (PDF) y phpqrcode (QR)
│   ├── models/        # Modelos de datos
│   └── views/         # Vistas por módulo
├── public/            # Punto de entrada público (index.php, css, js, img)
├── bk_basededatos.sql # Esquema y datos de ejemplo de la BD
└── .htaccess          # Reescritura de rutas hacia public/
```

## 📸 Capturas

_Próximamente._

## 👤 Autor

**Brayan Lopez** — [github.com/brylop](https://github.com/brylop)

## 📄 Licencia

Distribuido bajo la licencia **MIT**. Consulta el archivo [LICENSE](LICENSE) para más detalles.
