# 📊 Sistema de Domiciliaciones

Sistema web para consultar registros de domiciliaciones desde Google Sheets.

## 🚀 Demo

**[Ver Demo en Vivo](https://tu-usuario.github.io/domiciliaciones)** ← Actualiza esta URL después de publicar

## ✨ Características

- 📊 Visualización de datos en tabla interactiva
- 🔍 Filtros de búsqueda por Matrícula, Email y Área
- 📅 Ordenado automáticamente por fecha más reciente
- 📱 Diseño responsive (móvil, tablet, escritorio)
- 🔄 Actualización automática desde Google Sheets
- 🎨 Interfaz moderna y fácil de usar

## 📋 Requisitos

- Google Sheet con tus datos
- Cuenta de GitHub (gratis)

## ⚙️ Configuración

### Paso 1: Publicar tu Google Sheet

1. Abre tu Google Sheet
2. Ve a **Archivo** → **Compartir** → **Publicar en la web**
3. Selecciona la hoja específica
4. En formato, elige **"Valores separados por comas (.csv)"**
5. Haz clic en **Publicar**
6. Copia la URL que te da Google

### Paso 2: Configurar el proyecto

1. Descarga o clona este repositorio
2. Abre el archivo `index.html` con un editor de texto
3. Busca la línea 304:
   ```javascript
   const SHEET_URL = '';
   ```
4. Pega tu URL entre las comillas:
   ```javascript
   const SHEET_URL = 'https://docs.google.com/spreadsheets/d/e/TU-URL-AQUI';
   ```
5. Guarda el archivo

### Paso 3: Subir a GitHub

#### Opción A: Desde GitHub.com (más fácil)

1. Ve a [GitHub](https://github.com) e inicia sesión
2. Haz clic en el **+** → **New repository**
3. Nombre: `domiciliaciones`
4. Haz clic en **Create repository**
5. Haz clic en **uploading an existing file**
6. Arrastra el archivo `index.html`
7. Haz clic en **Commit changes**

#### Opción B: Con Git (línea de comandos)

```bash
git clone https://github.com/tu-usuario/domiciliaciones.git
cd domiciliaciones
# Copia aquí tu index.html configurado
git add .
git commit -m "Initial commit"
git push origin main
```

### Paso 4: Activar GitHub Pages

1. Ve a tu repositorio en GitHub
2. Haz clic en **Settings**
3. En el menú lateral, selecciona **Pages**
4. En **Source**, selecciona **main** (o master)
5. Haz clic en **Save**
6. ¡Tu sitio estará en `https://tu-usuario.github.io/domiciliaciones`!

## 📊 Formato de Datos

Tu Google Sheet debe tener estas columnas (en orden):

| Marca temporal | Area_Registro | Dirección de correo electrónico | Registro_SIU | Fecha_Proximo_Cargo | Monto_Domiciliacion | Matricula2 |
|----------------|---------------|----------------------------------|--------------|---------------------|---------------------|------------|
| 8 jul 2025, 16:48:08 | Exito Estudiantil | email@ejemplo.com | 8 jul 2025 | 10 jul 2025 | 51962406864 | 200588949 |

## 🔧 Uso

### Filtros

- **Matrícula**: Busca por número de matrícula exacto
- **Correo**: Busca por email exacto
- **Área**: Busca por área de registro exacta

Puedes usar uno o varios filtros al mismo tiempo.

### Actualizar datos

Los datos se actualizan automáticamente cada vez que:
- Cargas la página
- Haces clic en "🔍 Buscar"

No necesitas hacer nada más - los cambios en tu Google Sheet se verán automáticamente.

## 🐛 Solución de Problemas

### No cargan los datos

**Problema**: La página no muestra los datos de tu Google Sheet

**Soluciones**:
1. Verifica que publicaste el Sheet como **CSV** (no HTML)
2. Asegúrate de que la URL esté correctamente pegada en el código
3. Verifica que el Sheet esté publicado (no solo compartido)
4. Limpia el caché del navegador (Ctrl + Shift + R)

### Los filtros no encuentran nada

**Problema**: Los filtros no muestran resultados

**Soluciones**:
1. Verifica que estás escribiendo el valor **exacto** (incluyendo mayúsculas)
2. No agregues espacios al inicio o final
3. Haz clic en "🔄 Limpiar Filtros" para resetear

### Error de CORS

**Problema**: Error de "Cross-Origin Request Blocked" en la consola

**Soluciones**:
1. No abras el HTML directamente con `file://`
2. Usa GitHub Pages (opción recomendada)
3. O usa un servidor local (ej: `python -m http.server`)

## 💻 Desarrollo Local

Si quieres probar localmente antes de subir:

```bash
# Con Python 3
python -m http.server 8000

# Con Python 2
python -m SimpleHTTPServer 8000

# Con Node.js (si tienes npx)
npx http-server
```

Luego abre: `http://localhost:8000`

## 🔒 Seguridad

⚠️ **Importante**: Esta versión publica tu Google Sheet. Cualquiera con la URL del Sheet puede ver los datos.

Si tus datos son sensibles, considera:
- Usar una Service Account (versión backend)
- Limitar el acceso con autenticación
- No incluir información confidencial en el Sheet público

## 🎨 Personalización

### Cambiar colores

Edita las líneas 29-30 en `index.html`:
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

### Cambiar título

Edita la línea ~275:
```html
<h1>📊 Domiciliaciones</h1>
```

### Cambiar columnas

Si tu Sheet tiene columnas diferentes, ajusta el código en la función `parseCSV()` y `renderTable()`.

## 📱 Compatibilidad

- ✅ Chrome, Firefox, Safari, Edge (últimas versiones)
- ✅ Dispositivos móviles (iOS, Android)
- ✅ Tablets
- ✅ Internet Explorer 11+ (con limitaciones)

## 📄 Licencia

MIT License - Uso libre

## 🤝 Contribuciones

Las contribuciones son bienvenidas:

1. Fork el proyecto
2. Crea una rama (`git checkout -b feature/mejora`)
3. Commit tus cambios (`git commit -m 'Agrega mejora'`)
4. Push a la rama (`git push origin feature/mejora`)
5. Abre un Pull Request

## 📞 Soporte

Si tienes problemas:
1. Revisa la sección "Solución de Problemas"
2. Abre un Issue en GitHub
3. Incluye capturas de pantalla y mensajes de error

## 🙏 Agradecimientos

- Desarrollado para la gestión de registros de domiciliaciones
- Diseño inspirado en Google Sheets
- Iconos de emoji incluidos nativamente

---

**Desarrollado con ❤️ | 2025**
