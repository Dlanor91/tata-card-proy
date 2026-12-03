# Decisions

Decisiones técnicas y arquitectónicas relevantes. Historial de solo-append.
No registrar elecciones triviales.

## DEC-001 — App solo-cliente con persistencia en localStorage

- Fecha: Requiere confirmación (presente en docs de producto y código en 2026)
- Estado: Aceptada

### Contexto

El producto es un control personal de gasto semanal (“vale semanal”) usado desde el navegador.

### Problema

Hace falta estado durable entre recargas sin operar un backend.

### Opciones consideradas

1. API backend + base de datos
2. Solo `localStorage` del navegador
3. Sin persistencia (solo sesión)

### Decisión

Correr como SPA pura. Persistir `{ weeklyBudget, lines }` en `localStorage` bajo `tata-card:vale-semanal:v1`.

### Justificación

Documentado en [README.md](README.md): sin servidor, restauración en el mismo dispositivo/origen, se acepta no sincronizar entre dispositivos.

### Consecuencias

- Cero ops de API/DB.
- Datos por navegador; modo privado / cuota pueden bloquear el guardado.
- Cambios de esquema requieren versionar la clave / migrar.

### Alternativas descartadas

- Sync con backend — no está presente y queda fuera de alcance en la docs de producto.

---

## DEC-002 — Hosting en Azure Static Web Apps

- Fecha: Requiere confirmación (workflow presente desde el inicio del proyecto)
- Estado: Aceptada

### Contexto

La app emite un bundle estático de navegador.

### Problema

Hace falta CI de build y hosting para la SPA, incluido el routing client-side.

### Opciones consideradas

1. Azure Static Web Apps + GitHub Actions
2. Otros hosts estáticos (sin evidencia en el repo)

### Decisión

Desplegar con el workflow `Azure Static Web Apps CI/CD`: Node 22, `npm ci`, `npm run build`, subir `dist/tata-card/browser` con `skip_app_build: true`. Fallback SPA vía `public/staticwebapp.config.json`.

### Justificación

Encaja con la salida estática de Angular y aporta hooks de preview/cierre de PR en el workflow.

### Consecuencias

- El deploy depende del secreto `AZURE_STATIC_WEB_APPS_API_TOKEN_*`.
- Cambiar el path de salida exige actualizar el workflow.
- URL de producción confirmada: [https://delightful-river-06fbd671e.7.azurestaticapps.net/home-page](https://delightful-river-06fbd671e.7.azurestaticapps.net/home-page).

### Alternativas descartadas

- No documentadas en el repo.

---

## DEC-003 — HTML semántico y diálogos nativos frente a divs genéricos / Material

- Fecha: 2026-08-22 (regla de UI del proyecto + trabajo de feature)
- Estado: Aceptada

### Contexto

La UI necesita confirmaciones y estructura accesible; la skill `frontend-conventions-es` exige HTML semántico.

### Problema

Evitar wrappers no semánticos y mantener confirmaciones accesibles sin añadir `@angular/material` (no es dependencia).

### Opciones consideradas

1. `div` genérico + roles ARIA
2. Diálogos de Angular Material
3. `<dialog>` nativo + regiones semánticas (`section`, `table`, `footer`, `output`)

### Decisión

Usar HTML5 semántico; confirmaciones vía `<dialog showModal()>`. Material solo si se introduce como dependencia real más adelante; hoy CDK DragDrop cubre el reorder.

### Justificación

Skill `frontend-conventions-es` e implementación del producto; landmarks de accesibilidad y evita dependencia Material no usada.

### Consecuencias

- Los agentes no deben introducir layouts basados en `div` sin justificación.
- Abrir/cerrar el diálogo debe coordinarse con signals / `viewChild` de Angular.

### Alternativas descartadas

- `div`s clickeables y backdrops falsos sin `<dialog>`.

---

## DEC-004 — Commits en español (tipo Conventional Commits en inglés)

- Fecha: Requiere confirmación (skill `frontend-conventions-es`)
- Estado: Aceptada

### Contexto

Convención de equipo para legibilidad del historial git.

### Problema

Mensajes de commit en idiomas mezclados reducen consistencia.

### Decisión

Asunto/cuerpo en español; el **tipo** Conventional Commits sigue en inglés (`feat`, `fix`, …). Un cambio cohesivo por commit.

### Justificación

Skill `frontend-conventions-es` (sección de commits) y práctica del equipo.

### Consecuencias

- Al proponer commits, los agentes deben seguir este formato cuando el usuario lo pida.

### Alternativas descartadas

- Asuntos solo en inglés como estilo por defecto del equipo.

---

## DEC-005 — Favoritos que sobreviven al limpiar ítems

- Fecha: 2026-12-03
- Estado: Aceptada

### Contexto

Hay productos que se compran con frecuencia y se cargan en cada compra semanal. «Limpiar ítems» borraba todas las filas, obligando a reescribir también esos ítems habituales.

### Problema

Limpiar para una compra nueva debe ser rápido, pero conservar un ítem frecuente no debe conservar su cantidad ni su precio: ambos pueden variar en cada compra.

### Opciones consideradas

1. Seguir borrando todo al limpiar (comportamiento anterior)
2. Lista separada de favoritos/plantilla, con pantalla o menú propio para reinsertarlos
3. Flag `isFavorite` por fila, con estrella en la celda de descripción

### Decisión

Opción 3. Cada fila puede marcarse favorita con una estrella dentro de la celda de descripción, sin agregar una columna a la tabla. Al confirmar «Limpiar ítems»:

- Las filas no favoritas se eliminan.
- Cada favorita con descripción se conserva en su orden, con `quantity: 0` y `unitPrice: 0` (el usuario eligió explícitamente `0` y no el `1` de una fila nueva).
- Sin favoritas, queda una fila vacía como antes.

La papelera elimina la fila completa, también si es favorita: la estrella solo protege frente a limpiar. No se puede marcar favorita una fila sin descripción. El campo `isFavorite` se suma al JSON existente de `tata-card:vale-semanal:v1`; los datos sin ese campo se leen como no favoritos, sin cambiar la clave.

### Justificación

Cambio mínimo sobre el flujo actual: sin backend, sin pantalla nueva y sin romper el grid de la tabla, ya ajustado en móvil. El diálogo de limpiar informa cuántos favoritos se conservarán.

### Consecuencias

- El favorito actúa como plantilla de descripción reutilizable entre compras; cantidad y precio se cargan de nuevo cada vez.
- Si solo quedan favoritas ya reseteadas, «Limpiar ítems» se deshabilita para no abrir un diálogo sin efecto.
- Cambios futuros de esta regla deben mantener alineados código y documentos (ver regla en [Agent.md](Agent.md)).

### Alternativas descartadas

- Lista separada de favoritos: más UI y pasos para reinsertar ítems, innecesarios para este uso.
- Columna nueva para la estrella: comprime el grid de la tabla en teléfono.
