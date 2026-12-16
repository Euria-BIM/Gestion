<!-- Cabecera reservada: logotipo oficial OpenBIM Hub (isotipo de nodos conectados) en /assets. No redibujar ni recolorear. -->

# Gestión de Proyectos con ISO 19650

**OpenBIM Hub · Curso teórico-práctico · 5 jornadas × 3 h (15 h)**

> **Usa modelos IFC sin ser modelador.** Gestiona la información del proyecto con método PMP® e ISO 19650, de la necesidad del cliente a la entrega.

---

## Para quién es

| Perfil | Lo que se lleva |
|---|---|
| Jefes de proyecto | Un plan de gestión de la información listo para adaptar a su próxima licitación |
| Técnicos de la administración pública | Criterios para redactar requisitos (OIR, PIR, AIR, EIR) y evaluar ofertas |
| Ingenieros de obra civil | Flujos openBIM (IFC, IDS, BCF) para revisar y aprobar modelos sin modelar |

## Cómo funciona

- **Teoría corta, práctica larga.** Cada jornada dedica como máximo un tercio del tiempo a conceptos y el resto a ejercicios sobre un caso real de infraestructura.
- **Un caso, cinco jornadas.** Todo el curso trabaja sobre el [caso práctico](caso-practico/README.md): cada jornada produce un entregable que alimenta la siguiente.
- **Independencia tecnológica.** Usamos estándares abiertos y herramientas colaboradoras (**Plannerly**, **VDC Stack**) sin atarnos a un software propietario de modelado.

## Itinerario

| Jornada | Tema | Norma / marco | Entregable del alumno | Herramienta |
|---|---|---|---|---|
| [01](jornadas/01-fundamentos-pm-19650/README.md) | Fundamentos: gestión de proyectos + gestión de la información | ISO 19650-1, PMBOK® 6 | Mapa de partes y matriz de responsabilidades | — |
| [02](jornadas/02-requisitos-de-informacion/README.md) | Requisitos de información del cliente | ISO 19650-1 / -2 (5.1–5.2) | OIR → PIR → AIR → EIR del caso | Plannerly |
| [03](jornadas/03-licitacion-y-plan-de-ejecucion/README.md) | Licitación, BEP y planes de entrega | ISO 19650-2 (5.3–5.5) | BEP previo, TIDP y MIDP | Plannerly · VDC Stack (BEP Builder) |
| [04](jornadas/04-cde-y-flujos-openbim/README.md) | Entorno común de datos y flujos openBIM | ISO 19650-1 (12), -2 (5.6–5.7) | Flujo de estados del CDE, reglas IDS e incidencias BCF | Visor IFC abierto |
| [05](jornadas/05-control-entrega-y-cierre/README.md) | Control, seguridad, operación y cierre | ISO 19650-2 (5.8), -3, -5, -6 | Informe de control y lecciones aprendidas | Plannerly |

## Estructura del repositorio

```
├── jornadas/        Una carpeta por jornada: objetivos, agenda de 3 h y práctica
├── plantillas/      Plantillas de práctica (Markdown y CSV) reutilizables
├── caso-practico/   Enunciado y datos del caso de infraestructura civil
├── recursos/        Referencias normativas y bibliografía (sin textos con copyright)
└── assets/          Logotipo e imágenes oficiales de OpenBIM Hub
```

## Sobre las normas

Este repositorio es **público**. No contiene ni debe contener los textos de ISO 19650, UNE-EN ISO 19650 ni de la Guía del PMBOK®: están protegidos por derechos de autor. Citamos cláusulas y explicamos conceptos con nuestras palabras. Consulta cómo obtener las normas en [recursos/referencias.md](recursos/referencias.md).

## Guía de marca para colaboradores

| Uso | Valor |
|---|---|
| Fondo oscuro (pizarra) | `#0E1115` · `#1F2229` |
| Acento cian eléctrico | `#22C4D3` |
| Acento azul cobalto | `#2B9BE8` |
| Azul profundo | `#115D7D` |
| Blanco | `#FFFFFF` |
| Titulares | Space Grotesk |
| Texto | Inter |

- Destaca ideas clave con filetes verticales cian o azul y bloques cortos con conceptos en **negrita**.
- Imagen: fotografía aérea de infraestructuras civiles, gemelos digitales o esquemas de nodos. Nada de fotos genéricas de oficina.
- Logotipo arriba a la izquierda o en el pie reservado, respetando su zona de protección. No redibujar, deformar ni recolorear el isotipo.

---

**¿Quieres la próxima convocatoria?** Explora los itinerarios formativos y apúntate a los avisos en **[openbimhub.com](https://openbimhub.com)**.

<sub>PMP® y PMBOK® son marcas registradas del Project Management Institute, Inc. ISO 19650 es una norma de la Organización Internacional de Normalización.</sub>
