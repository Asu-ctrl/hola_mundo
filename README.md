# Hola Mundo — página inicial

Página HTML estática de bienvenida con el mensaje **HOLA MUNDO**, tipografía destacada y un diseño con gradientes, efecto cristal y animaciones suaves. Sirve como punto de partida para un proyecto o semillero.

## Contenido del repositorio

| Archivo      | Descripción                                      |
| ------------ | ------------------------------------------------ |
| `index.html` | Página principal (HTML, CSS embebido, sin build) |

## Requisitos

- Un navegador moderno (Chrome, Firefox, Safari, Edge).
- Conexión a internet la **primera vez** que cargues la página, para descargar la fuente [Outfit](https://fonts.google.com/specimen/Outfit) desde Google Fonts. Luego el navegador puede cachearla.

## Cómo ver la página en local

1. Clona o descarga el repositorio.
2. Abre `index.html` con tu navegador (doble clic o arrastrar el archivo a una ventana del navegador).

Opcional, con un servidor local:

```bash
# Python 3
python3 -m http.server 8080
```

Luego visita `http://localhost:8080` en el navegador.

## Subir el proyecto a Git

Si aún no inicializaste el repositorio en esta carpeta:

```bash
cd ruta/a/24_de_abril
git init
git add .
git commit -m "Página inicial Hola Mundo"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/TU_REPO.git
git push -u origin main
```

Sustituye la URL de `origin` por la de tu repositorio en GitHub, GitLab u otro servicio.

## Licencia

Puedes usar y modificar este código libremente para tus proyectos educativos o personales.
