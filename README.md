# Poster - Distribucio d'aplicacions en entorn Linux

## Com pujar a GitHub Pages amb el teu domini

### Pas 1: Crear repositori a GitHub
1. Ves a [github.com](https://github.com) i inicia sessio
2. Clica el boto **"+"** (a dalt a la dreta) > **"New repository"**
3. Posa-li nom: `poster-linux` (o el que vulguis)
4. Deixa'l **Public**
5. Clica **"Create repository"**

### Pas 2: Pujar els fitxers
Opcio A - Per web:
1. Al teu nou repositori, clica **"uploading an existing file"**
2. Arrossega els 3 fitxers d'aquesta carpeta:
   - `index.html`
   - `Poster_Distribucio_Linux_Joan_delTio.pdf`
   - `poster_preview.png`
3. Clica **"Commit changes"**

Opcio B - Per terminal (si tens git instal·lat):
```bash
git init
git remote add origin https://github.com/EL_TEU_USUARI/poster-linux.git
git branch -M main
git add .
git commit -m "Primer commit"
git push -u origin main
```

### Pas 3: Activar GitHub Pages
1. Al repositori, ves a **Settings** (pestaanya de dalt)
2. Al menu lateral esquerra, clica **Pages**
3. A **Source**, selecciona:
   - Branch: `main`
   - Folder: `/ (root)`
4. Clica **Save**
5. Espera 1-2 minuts i la teva web sera accessible a:
   ```
   https://EL_TEU_USUARI.github.io/poster-linux
   ```

### Pas 4: Configurar domini propi (opcional)
Si vols fer servir el teu domini (ex: `poster.joandeltio.cat`):

1. **Registrar domini** (a Cloudflare, Namecheap, GoDaddy...)

2. **Configura el DNS** al teu proveidor de domini:
   - Per domini apex (`tudominio.com`): Crea un registre **A** que apunti a:
     ```
     185.199.108.153
     185.199.109.153
     185.199.110.153
     185.199.111.153
     ```
   - Per subdomini (`poster.tudominio.com`): Crea un registre **CNAME** que apunti a:
     ```
     EL_TEU_USUARI.github.io
     ```

3. **Configura el domini a GitHub**:
   - Ves a Settings > Pages del repositori
   - A "Custom domain", escriu el teu domini (ex: `poster.joandeltio.cat`)
   - Clica **Save**
   - Espera uns minuts i marca la casella **Enforce HTTPS**

### Pas 5: Actualitzar el QR (IMPORTANT)
Un cop tinguis la URL final (sigui github.io o domini propi), has de regenerar el codi QR amb la nova URL.

Pots fer-ho amb qualsevol eina gratuita com [qr-code-generator.com](https://www.qr-code-generator.com) o similar, introduint la teva URL final.

Alternativament, si vols que ho faci jo, envia'm la URL final i actualitzare el pòster amb el QR correcte.
