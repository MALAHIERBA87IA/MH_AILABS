# MH AI LABS — Sistema visual Editorial Tech

Estado: dirección visual aprobada por Marco para preparación de desarrollo.
Fecha: 2026-12-05
Alcance: documentación de diseño. No modifica la página publicada ni el diagnóstico.

## 1. Dirección aprobada

- Estética: Editorial Tech.
- Hero: tipografía protagonista.
- Densidad: equilibrada.
- Movimiento: sutil.
- Responsive: mobile-first.
- Principio: tecnología aplicada con criterio humano; evitar estética genérica de IA.

## 2. Paleta de color

| Token | Valor | Uso |
|---|---|---|
| --mh-bone | #F5F5F0 | Fondo principal |
| --mh-night | #071426 | Fondo oscuro y contraste |
| --mh-blue | #2457D6 | Acción, enlaces y énfasis |
| --mh-lime | #C4F542 | Acento minoritario, estados y detalles |
| --mh-muted | #727B88 | Texto secundario |
| --mh-border | #DADDD8 | Bordes sobre fondo claro |
| --mh-white | #FFFFFF | Superficies y texto sobre oscuro |

El hueso domina la experiencia. Azul para jerarquía y acción. Lima como acento, no como color de fondo dominante. El objetivo aproximado de 15% de presencia lima es orientativo para la experiencia completa, no una cuota rígida por componente.

## 3. Tipografía

- Space Grotesk: títulos, encabezados, navegación y mensajes principales.
- IBM Plex: texto técnico, navegación auxiliar, etiquetas, datos y microcopy.

Nota de verificación: en conversaciones previas se escribió “IBM Plex Nano”. Antes de cargar archivos debe confirmarse el nombre exacto de la familia. IBM Plex Mono es una familia pública reconocible y una candidata probable, pero no se debe sustituir silenciosamente la denominación elegida por Marco. Verificar familia, licencia y archivos WOFF2 antes de integrarla.

Pesos objetivo:
- Space Grotesk: 400, 500, 600, 700.
- IBM Plex (familia confirmada): 400, 500, 600.

Escala de referencia en escritorio:
- Hero: clamp(3.5rem, 8vw, 6.5rem).
- H2: clamp(2.5rem, 5vw, 4rem).
- H3: 1.5rem–2rem.
- Texto: 1rem–1.125rem.
- Microcopy: 0.6875rem–0.8125rem.

La escala debe adaptarse al contenido real; evitar saltos de línea incómodos en móvil.

## 4. Layout y espaciado

- Contenedor máximo: 80rem (1280px).
- Padding horizontal móvil: 1.25rem.
- Padding horizontal escritorio: 3rem.
- Radio de tarjetas: 0.75rem–1.125rem.
- Espaciado vertical entre secciones: 3.5rem–5rem móvil; 5rem–7.5rem escritorio.
- Grid: 4 columnas móvil pequeño (flujo de una columna), 8 tablet, 12 escritorio; usar CSS Grid/Flexbox sin dependencia externa.

La densidad debe ser equilibrada: suficiente información para explicar servicios y productos, con espacio para lectura.

## 5. Componentes

- Header: marca, navegación breve, CTA de diagnóstico; menú móvil accesible.
- Hero: eyebrow editorial, titular tipográfico, bajada breve y dos CTA como máximo.
- ServiceCard: icono o índice, nombre, explicación, entregable y enlace.
- ProductCard: nombre, descripción, evidencia visual y estado verificable.
- StatusBadge: Disponible / En desarrollo / Prototipo / Concepto.
- CaseStudy: problema, solución, proceso, herramientas y resultado documentado.
- ProcessStep: Entender / Definir / Construir / Validar / Entregar.
- CTA final: invitación al diagnóstico y contacto.
- Footer: contacto, ubicación y enlaces esenciales.

No representar un producto como disponible si solo es concepto o prototipo. No inventar clientes, resultados, cifras, certificaciones ni integraciones.

## 6. Movimiento

- Transiciones cortas y discretas para hover/focus.
- Aparición de elementos solo cuando aporte jerarquía.
- No depender de parallax, scroll hijacking ni secciones sticky excesivamente largas.
- Evitar animaciones permanentes y efectos que afecten lectura o batería.
- Respetar prefers-reduced-motion y ofrecer una experiencia completa sin animación.
- Mantener scroll nativo y navegación predecible.

## 7. Responsive y accesibilidad

Mobile-first obligatorio:
- Diseñar primero para 360–390px.
- Revisar 320px, 375px, 768px, 1024px y 1440px.
- Navegación móvil accesible con teclado y lector de pantalla.
- Targets táctiles de al menos 44px.
- Contraste WCAG AA para texto normal.
- Focus visible.
- HTML semántico, labels explícitos y jerarquía de encabezados correcta.
- Evitar overflow horizontal.
- Optimizar imágenes y usar dimensiones explícitas para reducir CLS.

## 8. Restricciones técnicas

- Mantener HTML, CSS y JavaScript nativo mientras siga siendo suficiente.
- No incorporar framework ni librerías de animación sin necesidad demostrable.
- Mantener el diagnóstico existente en /diagnostico.html y su lógica funcional.
- Preservar #construimos como ancla de soluciones o redirigirla de forma compatible, sin romper enlaces existentes.
- Conservar metadatos SEO, canonical, Open Graph, Twitter Cards, JSON-LD, favicon, robots, sitemap, llms.txt y 404 existente.
- Revisar CSP de vercel.json antes de integrar fuentes externas. Preferir WOFF2 autoalojadas si la licencia lo permite; si se usa un proveedor externo, actualizar CSP de forma explícita y mínima.
- No desplegar directamente en main durante la fase de preparación.

## 9. Estructura de información objetivo

1. Inicio
2. Soluciones
3. Industrias
4. Productos
5. Proyectos
6. Laboratorio
7. Contacto / Diagnóstico

Las divisiones MH Intelligence, MH Creative, MH Automotive y Escuela IA pueden organizar contenido dentro de estas secciones. No deben convertirse automáticamente en micrositios.

## 10. Criterios de aceptación visual

- La página comunica en los primeros segundos qué hace MH AI LABS.
- El hero se entiende en móvil sin scroll horizontal.
- Los CTA principales son visibles y funcionales.
- Los colores y tipografías usan tokens compartidos.
- Las tarjetas mantienen jerarquía consistente.
- La información comercial distingue servicios, productos y prototipos.
- El diagnóstico existente sigue funcionando.
- La experiencia funciona sin animación.
- No hay errores de consola, enlaces rotos ni regresiones SEO.
- La página pasa revisión visual en móvil y escritorio antes de fusionarse.

## 11. Orden de implementación

1. Inventario y copia de seguridad del HTML/CSS/JS y assets existentes.
2. Crear tokens CSS y cargar tipografías verificadas.
3. Implementar header, navegación y hero.
4. Construir componentes de servicios y soluciones.
5. Incorporar industrias, productos y proyectos con datos comprobados.
6. Reorganizar laboratorio, metodología y contacto.
7. Armonizar visualmente diagnostico.html sin alterar su lógica.
8. Validar responsive, accesibilidad, rendimiento, SEO y seguridad.
9. Publicar mediante pull request y revisión; no reemplazar main sin validación.

