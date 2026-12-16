# Convención de nomenclatura de contenedores de información

> Ejercicio de la jornada 04. Adapta los campos al caso; documenta cada código en el estándar de información del proyecto.

## Estructura

```
PROYECTO-ORIGINADOR-VOLUMEN-NIVEL-TIPO-DISCIPLINA-NUMERO
```

| Campo | Longitud | Ejemplo | Significado |
|---|---|---|---|
| Proyecto | 3–6 | `VRV` | Código del proyecto |
| Originador | 3–6 | `EQA` | Organización que produce el contenedor |
| Volumen / sistema | 2–3 | `T01` | Tramo, estructura o sistema |
| Nivel / ubicación | 2–3 | `ZZ` | Nivel o localización (`ZZ` = varios) |
| Tipo | 2 | `M3` | Tipo de información (modelo, plano, informe…) |
| Disciplina | 1–2 | `S` | Disciplina |
| Número | 4 | `0001` | Secuencial |

## Metadatos obligatorios

| Metadato | Valores |
|---|---|
| Estado | Trabajo en curso · Compartido · Publicado · Archivado |
| Código de idoneidad | [definir lista del proyecto] |
| Revisión | P01, P02… (preliminar) · C01, C02… (contractual) |
| Clasificación | [sistema de clasificación acordado] |

## Ejemplo

`VRV-EQA-T01-ZZ-M3-S-0001` · Modelo IFC de estructura del tramo 1, estado Compartido, revisión P02.
