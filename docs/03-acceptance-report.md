# 03 — Reporte de aceptación

Estados: ✅ cumplido · 🟡 con desviación · ⬜ pendiente. Solo se marca ✅ lo verificado, con su evidencia.

- **Commit evaluado:** `cdf420f` (main, tras el PR #54).
- **Demos:** [Mallow & Crumb](https://mallow-and-crumb.vercel.app) y [Nerita Catering](https://nerita-catering.vercel.app).
- **Privacidad:** este reporte no incluye teléfonos, correos, claves ni IP. Las capturas de correo recibido y del panel de Web3Forms no se guardan en el repo; aquí solo se describen.

## Resumen

| ID    | Criterio                                                   | Estado | Evidencia                                                                     |
| ----- | ---------------------------------------------------------- | ------ | ----------------------------------------------------------------------------- |
| AC-01 | Lighthouse móvil ≥ 90 Perf / ≥ 95 resto                    | ✅     | Medianas de 3 corridas por demo, abajo                                        |
| AC-02 | `tsc -b` y `eslint` sin errores                            | ✅     | CI #50 en verde sobre main                                                    |
| AC-03 | `vitest --run` sin fallos                                  | ✅     | 40 archivos, 467 pruebas                                                      |
| AC-04 | Personalizable solo con `site.ts` (2 configuraciones)      | ✅     | Dos demos y pruebas por configuración                                         |
| AC-05 | Formulario valida, envía y ofrece WhatsApp                 | ✅     | Pruebas + envíos reales en las dos demos                                      |
| AC-06 | Error del proveedor: mensaje claro y salida por WhatsApp   | ✅     | Pruebas con fallo simulado                                                    |
| AC-07 | Navegable con teclado                                      | 🟡     | Pruebas automáticas y revisión de código; la prueba manual no fue concluyente |
| AC-08 | Secciones correctas a 375 y 1280 px                        | ✅     | 4 capturas de página completa                                                 |
| AC-09 | Desplegada en Vercel                                       | ✅     | Dos URLs públicas                                                             |
| AC-10 | README con guía de 5 pasos                                 | ✅     | README (PR #54)                                                               |
| AC-11 | Issues cerrados y commits trazables                        | ✅     | 24 issues cerrados y solo #27 abierto; commits con `(#N)`                     |
| AC-12 | Personalizador: resumen, total, anticipo y saldo correctos | ✅     | 59 pruebas + prueba manual                                                    |
| AC-13 | Selección llega al formulario, WhatsApp y correo           | ✅     | Prueba automática + prueba manual en producción                               |

## Detalle por criterio

### AC-01 · Lighthouse móvil

Prueba en producción, ventana de incógnito, perfil Mobile, 3 corridas por demo (19/11/2026).

| Demo            | Corrida     | Performance | Accessibility | Best Practices | SEO     |
| --------------- | ----------- | ----------- | ------------- | -------------- | ------- |
| Mallow & Crumb  | 1           | 99          | 96            | 100            | 100     |
|                 | 2           | 99          | 96            | 100            | 100     |
|                 | 3           | 98          | 96            | 100            | 100     |
|                 | **Mediana** | **99**      | **96**        | **100**        | **100** |
| Nerita Catering | 1           | 97          | 100           | 100            | 100     |
|                 | 2           | 99          | 100           | 100            | 100     |
|                 | 3           | 99          | 100           | 100            | 100     |
|                 | **Mediana** | **99**      | **100**       | **100**        | **100** |

Ambas demos cumplen la meta. Peso: `npm run weight` informa 175 KB en el peor caso (catering) frente a un presupuesto de 1536 KB.

### AC-02 · Tipos y lint

CI (`.github/workflows/ci.yml`) ejecuta `npm ci`, `npm run lint`, `npm run build` (incluye `tsc -b`) y `npm test`. La corrida #50 sobre main (commit `cdf420f`) terminó en verde en 52 s.

### AC-03 · Pruebas

`npm test`: 40 archivos y 467 pruebas, todas pasan, también en CI. Cubren formulario (`contactForm`, `ContactForm`, `useContactForm`), adaptador (`formProvider`), FAQ, navegación (`nav`, `Header`) y horarios (`hours`). Se subió `testTimeout` a 15 s (PR #52) porque la suite completa agotaba los 5 s por defecto en equipos lentos.

### AC-04 · Personalización solo con `site.ts`

Hay dos configuraciones de muestra: panadería (`src/content/site.ts`) y catering (`src/content/samples/catering.ts`), seleccionadas por modo de Vite (`npm run dev:catering`, `npm run build:catering`). Pruebas: `catering.test.ts`, `App.catering.test.tsx`, `site.test.ts`. Ambas están publicadas.

### AC-05 · Formulario

- Pruebas: `useContactForm.test.ts`, `ContactForm.test.tsx` y `formProvider.test.ts`.
- Prueba manual con el proveedor real (Web3Forms), 19/11/2026:
  - **Mallow & Crumb:** envío válido (correo recibido, asunto «Catering o mesa de postres»); envío inválido con un WhatsApp de 9 dígitos (muestra el error y no envía).
  - **Nerita Catering:** envío válido (correo recibido, asunto «Charolas o platillos por encargo»); envío inválido sin elegir «¿Qué necesitas?» (muestra el error y no envía).
- La clave de Web3Forms es pública por diseño (ADR 0003). En Vercel se carga como variable `VITE_FORM_KEY` de tipo Config.

### AC-06 · Error del proveedor

Pruebas con fallo simulado en `formProvider.test.ts`, `useContactForm.test.ts` y `ContactForm.test.tsx`: se muestra un mensaje claro y se ofrece enviar por WhatsApp. Mientras la clave es un marcador (`REEMPLAZA…`), el formulario no envía nada y ofrece WhatsApp.

### AC-07 · Teclado — 🟡

**Verificado automáticamente:**

- `Faq.test.tsx`: abrir y cerrar con Tab, Enter y Espacio.
- `Header.test.tsx`: cierre del menú con Escape.
- `Dialog`: foco atrapado dentro del personalizador, resto de la página inerte, cierre con Escape (`Dialog.test.tsx`).
- El honeypot del formulario queda fuera del orden de Tab (`tabIndex={-1}`).
- Revisión del código: las preguntas del FAQ son `<button>`, el menú usa `<a href>`, las opciones del personalizador son radios nativos con anillo `:focus-visible`, y hay un estilo global `:focus-visible`. Ningún componente quita elementos del orden de Tab ni intercepta teclas, salvo el diálogo y Escape en el menú.
- Al enviar el formulario, el panel de éxito o de error recibe el foco (`tabIndex={-1}` + `ref`), para que quien usa teclado o lector de pantalla lo perciba.
- Lighthouse Accessibility: 96 (panadería) y 100 (Nerita).

**Desviación:** la prueba manual de la autora no fue concluyente. En su equipo, Tab solo hacía scroll también en sitios ajenos (por ejemplo Wikipedia), por lo que se atribuye a un ajuste del navegador o del sistema y no al sitio. Observó, con el cursor, el contorno de foco en las preguntas del FAQ y en el configurador, y que Enter abre y cierra la pregunta enfocada. Queda pendiente repetir el recorrido completo en un equipo sin ese ajuste.

### AC-08 · Secciones a 375 y 1280 px

Capturas de página completa generadas con Playwright (Chromium) desde las URLs de producción, tras cargar todas las imágenes. Las de mayor altura se parten en tramos de 8000 px (WebP admite 16 383 px como máximo).

| Demo            | 1280 px                                                                                                           | 375 px                                                                                                                                                             |
| --------------- | ----------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Mallow & Crumb  | [parte 1](screenshots/acceptance/bakery-1280-p1.webp) · [parte 2](screenshots/acceptance/bakery-1280-p2.webp)     | [parte 1](screenshots/acceptance/bakery-375-p1.webp) · [parte 2](screenshots/acceptance/bakery-375-p2.webp) · [parte 3](screenshots/acceptance/bakery-375-p3.webp) |
| Nerita Catering | [parte 1](screenshots/acceptance/catering-1280-p1.webp) · [parte 2](screenshots/acceptance/catering-1280-p2.webp) | [parte 1](screenshots/acceptance/catering-375-p1.webp) · [parte 2](screenshots/acceptance/catering-375-p2.webp)                                                    |

Revisión: en ambos anchos se ven, de arriba abajo, Hero, Favoritos, Menú, (panadería: «Arma tu pastel»), Paquetes o eventos, Cómo pedir, Galería, Reseñas, Horarios y ubicación, FAQ y Formulario, sin desbordes horizontales ni imágenes sin cargar.

### AC-09 · Vercel

Publicadas y enlazadas desde el README: <https://mallow-and-crumb.vercel.app> y <https://nerita-catering.vercel.app>.

### AC-10 · README

Sección «Personaliza esta plantilla en 5 pasos», guía de fotos, aviso de privacidad de muestra, retiro de las muestras y lista de entrega (T22, PR #54).

### AC-11 · Trazabilidad

- Estado de los issues (30/11/2026, pestaña Issues del repo): **24 cerrados y 1 abierto** (#27, esta tarea, que se cierra con este PR). El tablero del proyecto muestra 24 tarjetas en Done y #27 en In Progress.
- `git log` (101 commits, 28 merges de PR): los commits referencian los issues #1–#3 y #7–#26, y los PR siguientes hasta el #54.
- El issue #4 (T02, PRD, spec técnica y ADRs) está cerrado desde el 20/10/2026; ningún commit lo menciona porque se cerró al inicio, antes de adoptar `Closes #N`. Su resultado es `docs/01-prd.md`, `docs/02-technical-spec.md` y `docs/adr/`.
- Los números #5 y #6 no son issues del repo (la búsqueda de `#6` no devuelve nada y la de `#5` solo encuentra PR que mencionan el texto), por lo que no hay nada que cerrar.

### AC-12 · Personalizador

Pruebas: `order.test.ts` (28: estimado, anticipo, saldo y resumen), `CakeCustomizer.test.tsx` (20: no continuar sin lo obligatorio) y `useOrderBuilder.test.ts` (11). Prueba manual (19/11/2026): pastel armado con total $980, anticipo $490 y saldo $490.

### AC-13 · De la selección al correo y WhatsApp

- Prueba automática: `App.test.tsx` (AC-13) y `ContactForm.test.tsx` (pastel precargado).
- Prueba manual en producción (19/11/2026): personalizador → «Solicitar este pastel» → formulario con el resumen editable (tipo «Pastel por encargo») → correo con la selección completa y los importes → enlace de WhatsApp decodificado con el mismo resumen.

## Pendientes y notas

1. **AC-07:** repetir la prueba manual de teclado en un equipo o navegador donde Tab enfoque enlaces.
2. Formspree (proveedor alternativo) no se probó con envíos reales.
3. El número de WhatsApp del repo es un marcador (`525500000000`); el repo es público y no debe guardar números reales.
