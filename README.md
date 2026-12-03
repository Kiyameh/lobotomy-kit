# 🧠✂️ lobotomy-kit

El agente llega a tu repo con mil ideas, cero contexto y ganas de inventarse un design system. Este kit le hace una lobotomía amable: le quita la improvisación y le deja el procedimiento.

No es un producto. Es el arnés que yo uso en Cursor: reglas que van siempre encendidas, huecos de contexto del proyecto y skills para no rellenar huecos sobre la marcha.

## ¿Qué hay dentro?

Copia `.cursor/` a un proyecto y listo. O clona esto y trastea.

- 📌 **`.cursor/rules`** — el palo del timón. Limpieza, flujo, y un router que obliga a leer el contexto *antes* de tocar código.
- 🗂️ **`.cursor/context`** — casillas vacías a propósito (`tech-stack`, `auth`, `tema`…). Si un archivo está vacío, no hay norma de proyecto. El agente no se la inventa.
- 🧰 **`.cursor/skills`** — recetas con nombre. Workflow (spec, TDD, review, cerrar feature), git, testing, prosa, y un `stack/` con TypeScript, CSS, Astro, React, Next, Vercel, Firebase, Mongo, Tailwind…

Las skills oficiales (Vercel, Firebase, Mongo…) vienen con enlace *upstream*. Las mías van a `version: 1` y se invocan por el nombre de la carpeta.

## Manías del kit (sí, las hay)

- 🧱 Primero la arquitectura de la información, luego el texto. Un content brief no escribe el artículo.
- 🔴🟢 Tests en costuras públicas, no espiando el interior del módulo.
- ✂️ Commits temáticos, no un commit-monstruo al final del día.
- 🌐 Contexto vacío = «por aquí no hay doctrina». Seguir con lo que sí está escrito.

Si el agente se pone creativo otra vez, no es magia: es que no cargó la skill. Vuélvele a poner el casco. 🪖
