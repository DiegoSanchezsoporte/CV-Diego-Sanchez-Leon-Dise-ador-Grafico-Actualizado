# 👔 Portafolio Web & ATS CV - Diego Sánchez León

Este proyecto ha sido diseñado con un enfoque dual: un **Portafolio Web Premium** para impresionar a clientes y reclutadores, y una estructura **Ultra-ATS Friendly** para superar los filtros automatizados de plataformas como LinkedIn, Indeed, Workday y SAP.

## 🚀 Despliegue Rápido

### 1. Desplegar en Netlify (30 segundos)
- **Método Drag & Drop:** Arrastra esta carpeta a [Netlify Drop](https://app.netlify.com/drop).
- **Método GitHub:**
  1. Sube tu código a un repositorio de GitHub.
  2. En Netlify, elige "Import from GitHub".
  3. El archivo `netlify.toml` ya está configurado para que todo funcione de inmediato.

### 2. Desplegar en GitHub Pages
1. Sube el código a un repo en GitHub.
2. Ve a **Settings > Pages**.
3. Selecciona la rama `main` y guarda.
4. Tu sitio estará en `https://tu-usuario.github.io/tu-repo/`.

---

## 🤖 Estrategia para pasar ATS (Plataformas)

Las plataformas como **LinkedIn, Indeed y Glassdoor** usan algoritmos (ATS) para leer tu CV. Para asegurar una puntuación alta (90%+ match):

1. **Usa el botón "Copy ATS Resume":** En la web, este botón copia una versión en texto plano optimizada. Pégala directamente en los campos de "Resumen" o "Experiencia" de los formularios de aplicación.
2. **Generar el PDF Perfecto:**
   - No uses exportadores de diseño complejos (Canvas/Photoshop) para el texto.
   - **Recomendación:** Abre `resume-ats.md` en VS Code, usa una extensión como "Markdown PDF" o simplemente copia el contenido de `resume-ats.txt` en un Word limpio (Fuente: Arial o Inter, Tamaño 11) y guarda como PDF.
3. **Keywords Incluidas:** El CV ya contiene palabras clave críticas como: *UI/UX, Branding, Figma, Motion Design, Accessibility, Design Systems, Adobe Creative Suite, Generative AI*.

---

## 🛠️ Estructura de Archivos
- `index.html`: Web interactiva con 3 temas (A: Foto, B: Avatar, C: Corporativo).
- `style.css`: Diseño moderno y responsivo.
- `main.js`: Lógica de idiomas y temas.
- `profile.jpg`, `avatar.png`: Imágenes de perfil.
- `project-01.jpg` a `project-09.jpg`: Imágenes del portafolio.
- `CV.pdf`: Tu currículum descargable.
- `resume-ats.txt`: **¡TU MEJOR ALIADO!** Texto plano sin columnas para copiar y pegar en portales.
- `resume-ats.md`: Versión profesional para leer en el repositorio.

## ✅ Checklist de Revisión Final
- [x] **SSL/HTTPS:** Netlify y GitHub lo activan automáticamente.
- [x] **SEO Labels:** Title y Description configurados para Google.
- [x] **ATS Scan:** Los títulos de sección usan nombres estándar (Experience, Education, Skills).
- [x] **Links:** Asegúrate de reemplazar los `#` por tus redes reales en `index.html`.

