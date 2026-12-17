# AI Log · Team LAMcitos · The UX Call 2026

**Herramienta principal:** Claude (Claude Code, app de escritorio). Todo el trabajo con IA de este log salió de dos sesiones guardadas en el historial local:

- **Sesión A · Roadmap:** `d812e0ee` · del 30 nov al 16 dic 2026 · el sitio `index.html`.
- **Sesión B · Prototipo:** `8ba39125` · 15 y 16 dic 2026 · la app `rendilitros_app.html`.

> **Cómo leerlo:** la columna *Prompt* resume lo que escribió el squad (citas textuales entre comillas). *Aportación de la IA* es lo que Claude generó. *Decisión del squad* se infiere de lo que el squad pidió después en el chat: **Luigi debe confirmarla antes de entregar**, porque la IA solo ve lo que se escribió ahí.

## 1. Registro de uso

| # | Fecha | Sesión | Prompt (resumen) | Aportación de la IA | Decisión del squad |
|---|-------|--------|------------------|---------------------|--------------------|
| 1 | 30 nov | A | Tomar el HTML de referencia y mejorarlo: "menos genérico y más específico", con "WAO", mostrando cómo hicimos propio el Hype Cycle, con los 4 roles y los siguientes pasos. Después: enfocarse también en gamificación, un carrito que se mueva con el scroll, ideas descartadas y conservadas. | Rediseño del sitio: Hype Cycle adaptado (carrito que avanza con el scroll), roadmap de 3 meses, squad y siguientes pasos. | Descartar IA conversacional, realidad virtual y hardware. Conservar modelos predictivos, gamificación, badges y retos, loyalty companion y eventos de temporada con IA. Quitar el ritual del Hype Cycle y el alcance del MVP. |
| 2 | 30 nov | A | Agregar "Team LAMcitos" arriba; pestañas como línea de tiempo que se muestran al hacer scroll; menos texto; foco en 3 meses; card de "todos trabajamos en conjunto"; siguientes pasos como calendario con avioncito a Config 2027. | Línea de tiempo con scroll, calendario con avión, card de trabajo en conjunto. | Cambios de estructura pedidos por el squad; la IA los aplicó. |
| 3 | 30 nov | A | Se adjuntaron fotos del equipo y se pidió centrarlas y ajustar su tamaño ("están enormes", "no están centradas", "muy arriba"). | Fotos en círculos, con ajuste de encuadre por persona. | El squad corrigió quién era quién y rechazó el encuadre tres veces. Ver errores de la IA (E1). |
| 4 | 30 nov | A | Fotos más pequeñas y en una línea, países de cada quien, y "otras variantes del primer mensaje". | 7 variantes de titular y etiqueta "Efecto WOW". | El squad eligió la **#7**: "Pasa de acumular puntos a subir de nivel." Quitó el pitch a Jose. |
| 5 | 1 dic | A | "¿Qué cambiaría para la persona usuaria con tu propuesta? (el efecto wow)" | Respuesta breve en texto. | Usada como guía del mensaje. |
| 6 | 10 dic | A | Agregar a la Fase 1 una sección marcada con Problem statement, Solution overview, Necesidad, User flow, Hype Cycle, Tecnologías e IAs, con dos PDFs de guía. | La IA hizo preguntas antes de empezar y redactó borradores marcados como "borrador del squad" y "por validar". | Pestañas internas dentro de la Fase 1; la IA redacta lo que falte; una sola versión; el filtro del 7 dic ya había pasado. |
| 7 | 10 dic | A | Mover equipo y calendario al inicio como intro; las pestañas son las fases; consultar antes de hacer el user flow. | Reestructura del sitio y primer user flow basado en el PDF. | Intro con héroe y calendario; pestañas = fases de la convocatoria; user flow con diagrama y pantallas. |
| 8 | 10 dic | A | Cinco imágenes de referencia para el look & feel: "que no deje de ser algo organizado y claro", pero "hable de gamificación". | Tema oscuro tipo cabina espacial, tarjetas de nivel, barra superior de progreso. | Aprobado el estilo del banner; después se pidió más legibilidad en las fases (ver #12). |
| 9 | 10 dic | A | 17 cambios: tarjetas rotas, mundo con rutas desde Guatemala, Honduras y Panamá, problem statement propio, "por qué ahora" con el Hype Cycle, dos flujos de usuario, modelo de datos predictivo, lenguajes, Claude como agente principal. | Todos los cambios, incluido un globo con rutas y avión, y dos flujos con diagramas y pantallas de baja fidelidad. | **Texto del problem statement escrito por el squad.** Decisión de quitar QR y registro en cola de Tecnologías. |
| 10 | 16 dic | A | Pestañas Equipo, Roadmap, Fase 1 y Fase 2; roadmap con menos colores; botones de agenda que no se encimen. | Navegación por pestañas, roadmap con un solo acento de color. | Calendario dentro de Roadmap (supuesto de la IA, sin confirmar). |
| 11 | 16 dic | A | Botón que abre el prototipo en otra pestaña y los 6 entregables de la Fase 2; pidió sugerencias de UX Writing. | Botón "Abrir prototipo", 6 pestañas de entregables, sugerencias de microcopy, glosario y arquitectura basada en el prototipo. | Las sugerencias de UX Writing son propuestas: las palabras finales las define Jose. |
| 12 | 16 dic | A | Alinear el flujo del sitio con el QR del prototipo. | Flujo 1 actualizado: la persona muestra su QR en estación, sin tickets ni escaneos. | Se adoptó el QR del prototipo. |
| 13 | 16–17 dic | A | Fecha de entrega al 16 dic; quitar el card de pits y poner solo quién lidera; documentar validación con friends and family y la decisión de quitar XP; hacer las fases más legibles y con mejor jerarquía. | Cambios aplicados; fases con fondo claro y mejor jerarquía. | **Decisión del squad:** eliminar los XP y dejar solo Rendipuntos, porque causaban confusión en varias entrevistas. |
| 14 | 15 dic | B | Brief de producto y UX pegado (objetivos, dos pilares: predictivo y gamificación, MVP) más una imagen de referencia. | Prototipo móvil `rendilitros_app.html`: onboarding, inicio con próxima carga estimada, Descubrir, QR, insignias hexagonales por rareza, premios. La IA lo probó por script, sin errores de consola. | Brief y prioridades definidos por el squad. |
| 15 | 16 dic | B | Cambios amplios al prototipo: marcas, retos, QR, onboarding, Rendipesos, login. | Reescritura completa del archivo. | "Los niveles suben con los Rendipuntos acumulados, aunque los canjees." El squad confirmó "Sí, así está bien". |
| 16 | 16 dic | B | "¿Por qué no lo hiciste?" | La IA explicó dos puntos donde interpretó el texto: el medidor de tanque y los niveles sin XP. | Pendiente de revisar por el squad. |

## 2. Errores de la IA y cómo se corrigieron

- **E1 · Fotos del equipo.** La IA asignó mal las fotos y las encuadró mal tres veces. El squad corrigió quién era quién y pidió ajustes hasta que quedaron centradas.
- **E2 · Tarjetas rotas.** Un nombre de clase CSS (`.d2`) se usaba para dos cosas distintas y deformaba la tarjeta de Dave, el mes 3 y una semana. La IA lo encontró después de que el squad lo reportó con una captura.
- **E3 · QR.** La IA supuso un "check-in por ubicación" para registrar la carga. El prototipo ya usaba un QR que muestra la persona, así que se corrigió.
- **E4 · Calendario en Roadmap.** Cuando un mensaje llegó cortado, la IA supuso dónde poner el calendario. Falta confirmarlo.
- **E5 · Vista previa.** Al principio la vista previa no abría por un permiso de macOS; la IA sirvió una copia del archivo desde otra carpeta.

## 3. Lo que no delegamos a la IA

- Elegir el problema, la propuesta de valor y el titular.
- Decidir qué ideas se descartan en el Hype Cycle.
- Entrevistar a personas y decidir la mejora (por ejemplo, quitar los XP).

## 4. Límites de este registro

- Está generado a partir del historial de las dos sesiones. No incluye otras herramientas que el squad haya usado fuera de ellas.
- Los prompts están resumidos. Los textos completos están en los archivos de historial en `~/.claude/projects/-Users-usuario-Documents-Hackathon/`.
- La IA no probó el prototipo en un celular real ni verificó con captura todas las pantallas; eso debe revisarlo el squad.
