# FlowDesk — Landing Page

> Landing page profesional para startup SaaS de productividad  
> Stack: HTML5 semántico · CSS3 modular · JavaScript Vanilla ES6+  
> Sin dependencias externas · 0 frameworks · Listo para producción

---

## 📁 Estructura del proyecto

```
flowdesk/
├── index.html                  # Documento principal
├── README.md                   # Esta documentación
│
├── css/
│   ├── variables.css           # Custom properties (colores, tipografía, espaciado)
│   ├── reset.css               # Reset CSS + normalize + accesibilidad
│   ├── base.css                # Tipografía, botones, componentes compartidos
│   ├── navbar.css              # Barra de navegación fija + drawer mobile
│   ├── hero.css                # Sección hero (badge, título, mockup dashboard)
│   ├── stats.css               # Franja de estadísticas
│   ├── features.css            # Sección características con tabs interactivos
│   ├── testimonials.css        # Grilla de testimonios
│   ├── cta.css                 # Sección de llamada a la acción con formulario
│   ├── footer.css              # Footer con columnas de links y redes sociales
│   ├── animations.css          # Keyframes + clases .reveal (scroll animations)
│   └── responsive.css          # Media queries (1024px, 900px, 640px, 480px)
│
├── js/
│   ├── navbar.js               # Scroll shadow, hamburger, drawer, active links
│   ├── animations.js           # IntersectionObserver para .reveal elements
│   ├── features.js             # Tabs de características + auto-ciclo + teclado
│   ├── counters.js             # Contadores animados con easing (IntersectionObserver)
│   └── form.js                 # Validación de email, submit handler, micro-interacciones
│
└── assets/
    ├── icons/
    │   └── favicon.svg         # Favicon SVG (compatible con todos los browsers modernos)
    └── images/                 # Directorio para imágenes adicionales (OG image, etc.)
```

---

## 🚀 Cómo usar

### Abrir localmente
Simplemente abre `index.html` en tu navegador. No requiere servidor.

```bash
# O con servidor local (recomendado para evitar CORS en fuentes)
npx serve .
# o
python3 -m http.server 3000
```

### Desplegar en producción
Compatible con cualquier hosting estático:
- **Vercel**: `vercel --prod`
- **Netlify**: arrastra la carpeta al dashboard
- **GitHub Pages**: sube el contenido a la rama `gh-pages`

---

## ✨ Características técnicas

| Feature | Implementación |
|---------|---------------|
| Navbar fija con blur | CSS `backdrop-filter` + JS scroll |
| Menú mobile | Drawer animado con overlay |
| Hero animado | CSS keyframes con `animation-delay` |
| Mockup de dashboard | HTML/CSS puro |
| Stats con contador | `IntersectionObserver` + `requestAnimationFrame` |
| Features con tabs | JS vanilla + teclado accesible + auto-ciclo |
| Barras de progreso | CSS `custom properties` + transición |
| Scroll reveal | `IntersectionObserver` con stagger delay |
| Formulario CTA | Validación regex + feedback visual |
| Accesibilidad | `aria-*`, `role`, `focus-visible`, SR-only |
| Tipografía | Sora (display) + DM Sans (body) vía Google Fonts |
| Responsive | Mobile-first, 4 breakpoints |
| Modo reducido | `prefers-reduced-motion` soporte |

---

## 🎨 Sistema de diseño

### Paleta de colores
```css
--navy:       #0A1628   /* Fondo principal */
--navy-mid:   #0E1F3D   /* Fondos de sección */
--blue:       #1E62D8   /* Color de marca */
--accent:     #3B9EFF   /* Acentos y highlights */
--sky:        #A8CFFF   /* Texto enfatizado */
--steel:      #7A90B0   /* Texto secundario */
--text-body:  #B8CBDF   /* Cuerpo de texto */
```

### Tipografía
- **Display / Headings:** Sora (800, 700, 600)
- **Body / UI:** DM Sans (500, 400, 300)

### Breakpoints
```
≤ 1024px  — Tablet landscape
≤  900px  — Tablet portrait (navbar mobile)
≤  640px  — Mobile grande
≤  480px  — Mobile pequeño
```

---

## 🔧 Personalización

### Cambiar nombre/marca
1. Busca y reemplaza `FlowDesk` en `index.html`
2. Actualiza los meta tags (og:title, og:description, twitter:*)
3. Edita el favicon en `assets/icons/favicon.svg`

### Cambiar colores
Edita `css/variables.css` — todos los colores están centralizados ahí.

### Conectar formulario a backend
En `js/form.js`, reemplaza el `setTimeout` simulado con tu llamada real:

```javascript
// Reemplaza esto:
setTimeout(() => { setSuccess(); }, 900);

// Con esto (ejemplo con fetch):
fetch('/api/register', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ email: value })
})
.then(res => res.json())
.then(() => setSuccess())
.catch(() => { /* manejo de error */ });
```

---

## ♿ Accesibilidad

- Todos los íconos decorativos tienen `aria-hidden="true"`
- Textos de íconos funcionales tienen `aria-label`
- El menú hamburguesa usa `aria-expanded` y `aria-controls`
- Los tabs de características implementan el patrón ARIA `tablist/tab/tabpanel`
- Navegación por teclado completa (Arrow keys en tabs)
- `.sr-only` para etiquetas de formulario visualmente ocultas
- Soporte completo `prefers-reduced-motion`
- `focus-visible` outline en todos los elementos interactivos

---

## 📋 Secciones incluidas

1. **Navbar** — Logo, links, CTAs, menú mobile con drawer
2. **Hero** — Badge animado, headline, subtítulo, dos CTAs, prueba social, mockup de dashboard
3. **Stats Strip** — 4 métricas con contadores animados
4. **Features** — 4 características con tabs interactivos y paneles visuales
5. **Testimonios** — 6 testimonios en grilla 3×2 con tarjeta destacada
6. **CTA** — Formulario de captura de email con validación
7. **Footer** — Brand, redes sociales, 4 columnas de links, badges de certificación

---

## 📝 Licencia

Este proyecto es de uso libre para proyectos personales y comerciales.

---

*Construido con ❤️ — HTML5 · CSS3 · JavaScript Vanilla*
