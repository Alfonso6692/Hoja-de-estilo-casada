# Configuración del Proyecto para Claude Code

## IMPORTANTE: CONFIGURACIÓN DE IDIOMA
- **Idioma de comunicación**: SIEMPRE responder en ESPAÑOL
- **Explicaciones**: En español claro y técnico
- **Sugerencias**: En español con ejemplos prácticos
- **Debugging**: Mensajes de error y soluciones en español

## Descripción del Proyecto
Proyecto web de práctica enfocado en efectos hover y transiciones CSS. Parte del curso Semana10 con implementación de interacciones visuales modernas.

## Estructura del Proyecto
```
/
├── index.html                    # Página principal
├── Semana10/
│   ├── css/
│   │   └── styles.css           # Estilos principales
│   └── js/
│       └── main.js              # Scripts JavaScript
├── css/
│   └── styles.css               # Estilos adicionales
└── CLAUDE.md                    # Este archivo
```

## Tecnologías Utilizadas
- **HTML5**: Estructura semántica
- **CSS3**: Transiciones, hover effects, responsive design
- **JavaScript**: Interactividad y efectos dinámicos
- **Git**: Control de versiones

## Estilo de Código y Preferencias

### Idioma
- **Comentarios**: En español
- **Variables CSS/JS**: En inglés (camelCase para JS, kebab-case para CSS)
- **Nombres de clases CSS**: En inglés, metodología BEM preferida

### Estructura CSS
```css
/* Usar este formato para comentarios */
.component {
    /* Properties in alphabetical order when possible */
}

.component__element {
    /* BEM methodology */
}

.component--modifier {
    /* BEM modifiers */
}
```

### Estructura JavaScript
```javascript
// Usar camelCase para variables y funciones
// Comentarios explicativos en español
const buttonElement = document.querySelector('.button');

function handleHoverEffect() {
    // Lógica aquí
}
```

## Comandos y Tareas Frecuentes

### Comandos de Desarrollo
- **Iniciar servidor local**: `npx live-server` o usar Live Server extension
- **Validar HTML**: Usar W3C validator
- **Optimizar CSS**: Usar autoprefixer cuando sea necesario

### Patrones de Diseño a Seguir
1. **Mobile-first**: Diseñar primero para móvil
2. **Progressive Enhancement**: Funcionalidad básica sin JavaScript
3. **Accesibilidad**: Seguir pautas WCAG 2.1
4. **Performance**: Optimizar cargas y transiciones

## Objetivos Específicos del Proyecto

### Efectos Hover Implementados
- Transiciones suaves en botones
- Cambios de color progresivos
- Transformaciones CSS (scale, rotate, etc.)
- Efectos de sombra dinámicos

### Funcionalidades a Desarrollar
- [ ] Botón con hover effect completo
- [ ] Transiciones CSS fluidas
- [ ] Responsive design
- [ ] Efectos de entrada/salida
- [ ] Optimización de performance

## Configuración de Claude Code

### Comandos Útiles para Este Proyecto
```bash
# Configuración inicial
/terminal-setup                   # Configurar terminal

# Análisis de código
Analiza mi CSS para optimizar las transiciones
Revisa la accesibilidad de mis botones hover
Sugiere mejoras para el responsive design

# Debugging
Ayuda a debuggear el efecto hover que no funciona
Explica por qué mi transición CSS no se ejecuta suavemente

# Mejoras
Sugiere efectos hover modernos para botones
Optimiza mi CSS para mejor performance
Añade efectos de loading o feedback visual
```

### Prompts Específicos Recomendados
1. **Para CSS**: "Mejora los efectos hover de mis botones manteniendo la accesibilidad"
2. **Para HTML**: "Revisa la estructura semántica y sugiere mejoras"
3. **Para JS**: "Añade interactividad sin afectar la performance"
4. **Para Responsive**: "Haz que el diseño sea completamente responsive"

## Buenas Prácticas Específicas

### CSS
- Usar `transform` y `opacity` para animaciones (mejor performance)
- Implementar `prefers-reduced-motion` para accesibilidad
- Mantener transiciones entre 200ms-500ms
- Usar `transition-timing-function` apropiadas

### HTML
- Estructura semántica con `<main>`, `<section>`, `<article>`
- Atributos `aria-*` para mejor accesibilidad
- Meta tags completos para SEO básico

### JavaScript
- Event delegation cuando sea posible
- Debouncing para eventos de scroll/resize
- Fallbacks para funcionalidad crítica

## Debugging y Testing

### Herramientas de Desarrollo
- Chrome DevTools para debugging CSS
- Firefox Developer Tools para Grid/Flexbox
- Lighthouse para performance audit
- Wave para accesibilidad

### Tests a Realizar
- [ ] Hover effects en diferentes dispositivos
- [ ] Performance en navegadores antiguos
- [ ] Accesibilidad con screen readers
- [ ] Responsive design en diferentes tamaños

## Recursos y Referencias
- [MDN Web Docs](https://developer.mozilla.org/) - Documentación web
- [CSS Tricks](https://css-tricks.com/) - Técnicas CSS
- [Can I Use](https://caniuse.com/) - Compatibilidad navegadores

## Notas del Proyecto
- Enfoque en aprendizaje práctico de CSS moderno
- Experimentar con nuevas técnicas de hover
- Mantener código limpio y bien comentado
- Documentar decisiones de diseño importantes

---
*Actualizado por última vez: [Fecha]*