# Feliz cumple Topoyiyo

Página estática: `index.html` en la raíz del repo (lista para GitHub Pages).

## Subir a GitHub

1. Crea un repositorio vacío en GitHub (sin README ni .gitignore si quieres evitar conflictos).
2. En esta carpeta, ejecuta (cambia `TU_USUARIO` y `TU_REPO`):

```bash
git remote add origin https://github.com/TU_USUARIO/TU_REPO.git
git push -u origin main
```

## Activar GitHub Pages

1. En el repo: **Settings** → **Pages** (menú izquierdo).
2. En **Build and deployment** → **Source**: elige **Deploy from a branch**.
3. **Branch**: `main`, carpeta **`/ (root)`** → **Save**.
4. En unos minutos la web quedará en `https://TU_USUARIO.github.io/TU_REPO/` (GitHub muestra el enlace en la misma pantalla de Pages).

> Si usas un repo **privado**, GitHub Pages puede requerir plan de pago según tu cuenta; con repo **público** suele ser gratis.
