# FIAFLIGHTS

Proyecto de maquetado web estático para una página de reservas de viajes, vuelos y paquetes.

## Descripción

Sitio web estático diseñado como maqueta de una agencia de viajes. Incluye:

- Cabecera con navegación principal
- Hero section con llamado a la acción
- Filtros de búsqueda de vuelo (origen, destino, fechas, pasajeros)
- Secciones de servicios, destinos populares, paquetes destacados y reseñas
- Estilo visual moderno con diseño responsive

## Estructura del proyecto

- `public_html/index.html`: página principal del proyecto
- `public_html/assets/css/style.css`: estilos personalizados
- `public_html/assets/img/`: imágenes usadas en la maqueta
- `public_html/assets/font/`: fuentes y recursos de tipografía

## Tecnologías

- HTML5
- CSS3
- Bootstrap 5 (CDN)
- Google Fonts

## Uso

1. Abrir `public_html/index.html` en el navegador.
2. Si de preferencia usa un servidor local, puede servir la carpeta `public_html`.

## Cómo subir el proyecto a Git

1. Abrir la terminal en la carpeta del proyecto.
2. Inicializar el repositorio:

```bash
git init
```

3. Agregar los archivos y hacer el primer commit:

```bash
git add .
git commit -m "Agregar proyecto FIAFLIGHTS"
```

4. Si ya tiene un repositorio remoto, enlazarlo y subirlo:

```bash
git remote add origin <URL-del-repositorio>
git branch -M main
git push -u origin main
```

## Notas

- Este proyecto es una maqueta visual y no incluye lógica de backend ni gestión real de reservas.
- Los formularios y botones son de ejemplo y no realizan envíos reales.
