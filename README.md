# AHR POS — Instrucciones para compilar a .exe

## Requisitos previos

1. Instala **Node.js LTS** desde https://nodejs.org  
   (Elige la versión LTS, 20.x o superior)

2. Verifica la instalación abriendo una terminal (CMD o PowerShell):
   ```
   node --version
   npm --version
   ```

---

## Estructura del proyecto

Organiza tu carpeta así **antes de compilar**:

```
ahr-pos/
├── main.js           ✅ (incluido)
├── package.json      ✅ (incluido)
├── index.html        ⚠️ copia tu archivo aquí
├── db-adapter.js     ⚠️ copia tu archivo aquí
└── assets/
    └── icon.ico      ⚠️ opcional, ícono de la app (256x256px)
```

> Si no tienes icon.ico, elimina las líneas que lo mencionan en main.js y package.json,
> o crea una carpeta "assets" vacía (Electron usará su ícono por defecto).

---

## Pasos para compilar

### 1. Abre una terminal en la carpeta del proyecto
   - En Windows: Shift + Click derecho → "Abrir ventana de PowerShell aquí"

### 2. Instala las dependencias
```bash
npm install
```
⏳ Esto puede tardar 2-5 minutos la primera vez (descarga ~150 MB)

### 3. Prueba que funciona antes de compilar
```bash
npm start
```
Debe abrir el POS en una ventana de escritorio.

### 4. Compila el instalador .exe
```bash
npm run build
```
⏳ Puede tardar 3-8 minutos.

### 5. Encuentra tu .exe
El instalador aparecerá en:
```
ahr-pos/dist/AHR POS Setup 1.0.0.exe
```

---

## Opciones de compilación

| Comando | Resultado |
|---|---|
| `npm run build` | Instalador .exe (recomendado) |
| `npm run build:portable` | .exe portable, sin instalación |

---

## Notas importantes

- El `.exe` funciona en cualquier Windows 10/11 **sin necesitar Node.js** instalado.
- Los datos de SQLite se guardan en: `C:\Users\<usuario>\AppData\Roaming\ahr-pos\`
- Si cambias el `index.html`, debes volver a compilar con `npm run build`.
- Para actualizar la versión, cambia `"version"` en `package.json` antes de compilar.

---

## Solución de problemas comunes

**Error: "electron no encontrado"**  
→ Ejecuta `npm install` nuevamente.

**La ventana abre pero el POS no carga**  
→ Verifica que `index.html` y `db-adapter.js` estén en la misma carpeta que `main.js`.

**Error de SQLite en db-adapter.js**  
→ Puede necesitar recompilar módulos nativos. Ejecuta:
```bash
npm install --save-dev @electron/rebuild
npx electron-rebuild
```
