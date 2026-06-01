# Supermercado Azul - Sitio web estático

Este proyecto contiene un sitio web estático de un supermercado con:

- Menú siempre disponible en todas las páginas
- 4 páginas principales: Inicio, Productos, Carrito y Mi Perfil
- Página de inicio con promociones, categorías y productos
- Carrito de compras con productos estáticos
- Pie de página con nombre del programador e identificador numérico
- Diseño en HTML y CSS compatible con Apache / Linux

## Archivos

- `index.html` - Página de inicio
- `productos.html` - Página de productos
- `carrito.html` - Página del carrito de compras
- `perfil.html` - Página de perfil del usuario
- `styles.css` - Estilos compartidos

## Cómo usar en Linux con Apache

1. Copia todos los archivos al directorio raíz del servidor Apache, por ejemplo `/var/www/html`.
2. Asegúrate de que Apache está instalado y en ejecución:

```bash
sudo apt update
sudo apt install apache2 -y
sudo systemctl enable apache2
sudo systemctl start apache2
```

3. Accede al sitio desde un navegador usando la IP o el dominio del servidor.

## Despliegue en Azure o DriveToWeb

- Para Azure Static Web Apps o App Service, sube estos archivos como sitio web estático.
- Para DriveToWeb, puedes usar el directorio con estos archivos y obtener un enlace público.

## Personalización

- Reemplaza `[Tu Nombre]` y `[Tu Identificador Numérico]` en cada archivo HTML.
- Cambia la imagen de perfil a tu propia foto si deseas.
