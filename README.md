# EasyMenu 🥗

Aplicación web para nutricionistas de comedores escolares: genera el menú del mes en minutos respetando **alérgenos, dietas y pautas nutricionales**, y calcula automáticamente el **pedido de ingredientes por proveedor** y las fichas técnicas.

> Repositorio de presentación: capturas y descripción. El código es privado.

<p align="center">
  <img src="docs/01-inicio.png" width="48%" alt="Inicio" />
  <img src="docs/02-menu-mensual.png" width="48%" alt="Menú mensual con coste y cumplimiento de normativa" />
</p>
<p align="center">
  <img src="docs/03-semana.png" width="48%" alt="Tablero semanal con alérgenos y kcal" />
  <img src="docs/04-recetas.png" width="48%" alt="Biblioteca de recetas" />
</p>

## Por qué existe

Preparar un menú escolar a mano supone cumplir a la vez frecuencias semanales (pescado, legumbre, fritos…), evitar alérgenos y calcular cantidades por proveedor. EasyMenu hace todo eso de forma **determinista, sin IA en los cálculos**: la IA no puede inventarse un alérgeno ni una cantidad.

## Lo más destacado

- Planificador que respeta el Real Decreto 315/2025, la temporada, el coste y la variedad.
- Validación de cada menú: errores que impiden guardar (alérgeno, dieta) y avisos nutricionales.
- Tablero semanal editable, con cambio de plato, bloqueo y arrastre táctil.
- Pedido por proveedor, fichas técnicas y PDF imprimible.
- Nutrición calculada con la tabla Ciqual.
- Pruebas automáticas de las reglas y los cálculos.

## Stack

Next.js · TypeScript · Tailwind CSS · shadcn/ui · PostgreSQL · Prisma

## Cómo se ha hecho

Diseñé la aplicación y la interfaz (flujos, pantallas y reglas) y la he construido con ayuda de IA (Claude Code), revisando y probando cada cambio.
