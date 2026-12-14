# Gordo Cabeza — sitio web

Sitio de una sola página para la hamburguesería Gordo Cabeza (Mendoza). Todo
el HTML, CSS, JS, imágenes y el logo están incrustados en **`index.html`**:
no hay build, no hay dependencias, no hay que instalar nada.

## Estructura

```
index.html   ← el sitio completo (esto es lo único que se publica)
assets/
  img/products/*.webp     ← fotos de productos ya optimizadas (fuente, por si hay que reeditar la página)
  logo-gordocabeza.jpg    ← logo original (fuente)
```

## Previsualizar en tu computadora

No hace falta instalar nada. Alcanza con abrir `index.html` directamente en
el navegador, o levantar un servidor local:

```powershell
python -m http.server 5500
```

y entrar a `http://localhost:5500`.

## Publicar

### 1. Subir a GitHub

```powershell
git remote add origin https://github.com/TU-USUARIO/gordo-cabeza.git
git branch -M main
git push -u origin main
```

(Creá antes el repositorio vacío en GitHub, sin README ni .gitignore, y
reemplazá la URL por la tuya.)

### 2. Publicar en Vercel

- Entrá a [vercel.com/new](https://vercel.com/new), importá el repositorio
  de GitHub y hacé clic en **Deploy**. Vercel detecta que es un sitio
  estático automáticamente (no hace falta configurar nada: sin framework,
  sin build command, sin output directory).
- O, si tenés la CLI de Vercel instalada:
  ```powershell
  npx vercel --prod
  ```

## Pendientes de confirmar con el dueño

- Carta y precios oficiales por sucursal (los precios actuales son los de
  la carta de Godoy Cruz, dic. 2026; pueden variar en otros locales).
- Fotos para "American" y "Crispy" (no había foto provista para esos dos).
- Horario del local "Godoy Cruz Bar": puede diferir del horario general.
- Identidad y dirección de las sucursales "Corredor" y "Panamericana"
  mencionadas en los destacados de Instagram (no incluidas en el sitio por
  no estar confirmadas).
- Logo en alta resolución (el usado es de 150×150, bajado de Instagram).
