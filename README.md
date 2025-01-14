# Tienda Online - Prueba Técnica

Este proyecto es una prueba técnica que implementa una tienda online básica utilizando **Laravel 7** para el backend y **Angular 16.2.16** para el frontend, con **MySQL 5+** como base de datos. A continuación, se detallan los pasos para ejecutar el proyecto, las tecnologías utilizadas y las implementaciones realizadas.

---

## Puntos de la Prueba Técnica Cumplidos

1. **CRUD de productos.**
2. **Carrito de compras.**
3. **Login y Perfiles de usuarios.**
4. **Interfaz de usuario.**
5. **Laravel 7 y MySQL 5+.**
6. **Utilización de Git para el control de versiones y documentación del código.**

---

## Funcionalidades Implementadas

### General
- **Login controlado mediante tokens Sanctum de Laravel:** Gestión de sesiones segura mediante la generación y uso de tokens.
  
### Vista de Administrador
- **CRUD de productos:** Creación, lectura, actualización y eliminación de productos.
- **Paginado funcional:** La lista de productos incluye una navegación paginada eficiente.
- **Búsqueda de productos funcional:** Filtro dinámico para encontrar productos específicos rápidamente.

### Vista de Cliente
- **Listado de productos:** Muestra los productos disponibles en la tienda.
- **Paginado y búsqueda funcionales:** Experiencia de usuario optimizada para navegar y encontrar productos fácilmente.
- **Carrito de compras parcialmente funcional:**
  - Permite la adición y sustracción de productos.
  - La información del carrito se almacena localmente en el navegador utilizando `localStorage`.
- **Visualización de detalles del producto:** Los usuarios pueden consultar información detallada de cada producto.

---

## Requisitos

Antes de comenzar, asegúrate de tener instalados los siguientes requisitos:

- **PHP** (versión 7.2.5 o superior).
- **Composer** (para gestionar las dependencias de Laravel).
- **Node.js** y **npm** (para gestionar las dependencias de Angular).
- **MySQL 5+**.

---


## Pasos para Ejecutar el Proyecto

### Backend (Laravel)

1. **Clona el repositorio:**

   Si aún no has clonado el repositorio, usa el siguiente comando:

   ```bash
   git clone <URL_DEL_REPOSITORIO>
   cd <directorio_del_proyecto>

Instala las dependencias de Laravel:

Asegúrate de estar en el directorio del backend y ejecuta:
```bash
composer install
```
Copia el archivo .env.example y renómbralo a .env. Luego, edita este archivo para configurar la conexión a la base de datos:
```bash
cp .env.example .env
```

Ajusta los parámetros de conexión a tu base de datos MySQL:
```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=nombre_de_tu_base_de_datos
DB_USERNAME=usuario
DB_PASSWORD=contraseña
```
Genera la clave de la aplicación:
Ejecuta el siguiente comando para generar una clave única para la aplicación:
```
php artisan key:generate
```
Realiza las migraciones:
```
php artisan migrate
```

Inicia el servidor de desarrollo:
```
php artisan serve
```
El backend estará disponible en http://localhost:8000.
