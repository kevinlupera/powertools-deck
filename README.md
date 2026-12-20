# Lambda en producción sin reinventar la rueda

Charla de 20 minutos sobre [Powertools for AWS Lambda](https://github.com/aws-powertools) para devs nuevos en Lambda. Hecha con [Slidev](https://sli.dev).

## Comandos

```bash
pnpm install
pnpm aws-icons <ruta-del-paquete-de-iconos-descomprimido>   # una vez, ver abajo
pnpm dev      # http://localhost:3030, presentador en /presenter
pnpm build    # sitio estático en dist/
pnpm shoot    # capturas en shots/ + auditoría (fuente, contraste, desborde)
pnpm test
```

Íconos: descarga el paquete oficial en <https://aws.amazon.com/architecture/icons/>, descomprímelo y pasa la ruta a `pnpm aws-icons`. Se copian sin modificar a `public/icons/aws/`.

## Estructura

| Ruta | Qué es |
|---|---|
| `slides.md` | Las 10 slides con notas |
| `diagrams/*.diagram.json` | Diagramas como código (`AwsDiagram`) |
| `components/` | `AwsDiagram`, `Bars`, `SpeakerCard`, `Quiz` |
| `setup/shiki.ts` | Temas de código de alto contraste |
| `styles/index.css` | Estilo Clean (tokens compartidos) |

## Guion (20 min)

| Min | Slide | Contenido |
|---|---|---|
| 0–1 | 1 | Portada y promesa |
| 1–2 | 2 | Quién habla |
| 2–5 | 3 | Problema: sin / con Powertools |
| 5–7 | 4 | Cuatro lenguajes (estrellas en GitHub) |
| 7–10 | 5 | Logger |
| 10–13 | 6 | Tracer |
| 13–16 | 7 | Metrics |
| 16–18 | 8 | Idempotency |
| 18–19 | 9 | Más herramientas |
| 19–20 | 10 | Instalación, enlace y preguntas |

## Analogía

Powertools es una caja de herramientas: cada utilidad (Logger, Tracer, Metrics, Idempotency) es una herramienta lista para usar.

## Datos y fuentes

Consultados el 2026-12-20 en <https://docs.aws.amazon.com/powertools/python/latest/> y <https://github.com/aws-powertools>. Las estrellas de GitHub cambian: re-verificar antes del evento.

## Controles

Flechas o espacio para avanzar, `o` vista general, `d` modo oscuro. Mantén las notas en `/presenter`, nunca en la pestaña compartida.
