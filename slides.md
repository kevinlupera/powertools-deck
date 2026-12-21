---
theme: default
title: "Lambda en producción sin reinventar la rueda"
info: "Introducción a Powertools for AWS Lambda para devs nuevos en Lambda."
author: "Kevin Lupera"
colorSchema: dark
duration: 20min
timer: countdown
fonts:
  sans: JetBrains Mono
  mono: JetBrains Mono
htmlAttrs:
  lang: es
routerMode: hash
favicon: favicon.svg
seoMeta:
  ogTitle: "Lambda en producción sin reinventar la rueda"
  ogDescription: "Powertools for AWS Lambda: Logger, Tracer, Metrics e Idempotency."
  ogImage: https://kevinlupera.github.io/powertools-deck/og.png
  ogUrl: https://kevinlupera.github.io/powertools-deck/
  twitterCard: summary_large_image
  twitterImage: https://kevinlupera.github.io/powertools-deck/og.png
transition: slide-left
layout: cover
block: Apertura
minute: 0–1
---

# Lambda en producción sin reinventar la rueda

Powertools for AWS Lambda: la caja de herramientas para logs, trazas y métricas.

<!--
Promesa: al final sabés qué resuelve Powertools y cómo activar Logger, Tracer, Metrics e Idempotency con un decorador cada uno.
Puente: "primero, quién habla".
-->

---
block: Apertura
minute: 1–2
---

# Quién habla

<SpeakerCard name="Kevin Lupera" role="Speaker" />

<!--
Una frase de por qué te importa el tema. TODO: completar rol, datos y contacto en SpeakerCard.
Puente: "veamos qué problema resuelve Powertools".
-->

---
layout: two-cols
block: Problema
minute: 2–5
---

# Cada equipo reescribe logs, trazas y métricas

### Sin Powertools

- Formato de logs propio en cada función
- Instrumentación de trazas a mano
- Código propio para publicar métricas

::right::

### Con Powertools

- Logs estructurados en JSON
- Trazas con un decorador
- Métricas sin llamar a la API de CloudWatch

> 🧰 **La caja de herramientas:** cada utilidad es una herramienta lista para usar.

<!--
Decí: no es magia, es el código que todos terminamos escribiendo, ya empaquetado.
Fuente: https://docs.aws.amazon.com/powertools/python/latest/ (consultado 2026-12-20).
Puente: "¿en qué lenguajes existe?".
-->

---
layout: kicker
kicker: "Los lenguajes"
block: Problema
minute: 5–7
---

# Powertools existe en cuatro lenguajes

<Bars :items="[{ label: 'Python', value: 3305 }, { label: 'TypeScript', value: 1798 }, { label: 'Java', value: 321 }, { label: '.NET', value: 180 }]" unit="Estrellas en GitHub" as-of="20-dic-2026" />

<!--
Hoy usamos Python en los ejemplos; la idea es la misma en los otros tres.
Fuente: https://github.com/aws-powertools (estrellas por repositorio, consultado 2026-12-20). Re-verificar antes del evento.
Puente: "empecemos por los logs".
-->

---
layout: kicker
kicker: "Herramienta 1/4 · Logger"
analogy: "Caja de herramientas"
analogyLabel: "analogía"
block: Herramientas
minute: 7–10
---

# Logger convierte cada log en JSON estructurado

Un logger opinado: la salida es JSON. Pulsa ▶ para ejecutarlo aquí mismo.

```python {monaco-run} {autorun:false}
import micropip
await micropip.install("aws-lambda-powertools")
from aws_lambda_powertools import Logger
logger = Logger(service="payments")
logger.info("pago recibido")
```

<!--
Fuente: https://docs.aws.amazon.com/powertools/python/latest/core/logger/ (consultado 2026-12-20).
Demo en vivo: Pyodide ejecuta Powertools en el navegador (necesita red la primera vez; ensayar antes en línea).
En una Lambda real el decorador es `@logger.inject_lambda_context` sobre el handler y añade el contexto de Lambda a cada línea.
Puente: "ahora, ¿qué hizo esa petición?".
-->

---
layout: kicker
kicker: "Herramienta 2/4 · Tracer"
analogy: "Caja de herramientas"
analogyLabel: "analogía"
block: Herramientas
minute: 10–13
---

# Tracer agrega X-Ray con un decorador

Un envoltorio fino sobre el SDK de AWS X-Ray para Python.

```python
tracer = Tracer()
@tracer.capture_lambda_handler
def lambda_handler(event: dict, context: LambdaContext) -> str:
```

<AwsDiagram name="tracer" />

<!--
Fuente: https://docs.aws.amazon.com/powertools/python/latest/core/tracer/ (consultado 2026-12-20).
Puente: "y los números del negocio".
-->

---
layout: kicker
kicker: "Herramienta 3/4 · Metrics"
analogy: "Caja de herramientas"
analogyLabel: "analogía"
block: Herramientas
minute: 13–16
---

# Metrics publica métricas sin llamar a la API de CloudWatch

```python
metrics = Metrics()
@metrics.log_metrics
def lambda_handler(event: dict, context: LambdaContext):
    metrics.add_metric(name="SuccessfulBooking", unit=MetricUnit.Count, value=1)
```

<AwsDiagram name="metrics" />

<!--
Las métricas salen por stdout en formato EMF (Embedded Metric Format) y CloudWatch las interpreta.
Fuente: https://docs.aws.amazon.com/powertools/python/latest/core/metrics/ (consultado 2026-12-20).
Puente: "¿y si la misma petición llega dos veces?".
-->

---
layout: kicker
kicker: "Herramienta 4/4 · Idempotency"
analogy: "Caja de herramientas"
analogyLabel: "analogía"
block: Herramientas
minute: 16–18
---

# Idempotency evita ejecutar dos veces la misma petición

<div class="mb-8"><AwsDiagram name="idempotency" /></div>

> ⏱️ Por defecto el resultado guardado expira en 1 hora (3600 segundos). Almacenamiento por defecto: DynamoDB.

<!--
Una petición repetida con la misma entrada devuelve el resultado guardado.
Fuente: https://docs.aws.amazon.com/powertools/python/latest/utilities/idempotency/ (consultado 2026-12-20).
Puente: "hay más herramientas en la caja".
-->

---
layout: kicker
kicker: "Y hay más"
layout: kicker
kicker: "La caja completa"
analogy: "Caja de herramientas"
analogyLabel: "analogía"
block: Cierre
minute: 18–19
---

# Cada herramienta usa un servicio de AWS

<Embed src="diagrams/powertools.html" title="Lambda con Powertools: Logger, Tracer, Metrics e Idempotency y los servicios de AWS que usan" theme="dark" />

<!--
Diagrama interactivo hecho con Archify (clic en los nodos para explorar). Fuente: https://docs.aws.amazon.com/powertools/python/latest/ (consultado 2026-12-20).
Y hay más herramientas: Event Handler (rutas para API Gateway, ALB y más), Parameters (parámetros y secretos con caché), Batch Processing (fallos parciales en SQS y streams), Parser (validación con Pydantic) y Feature Flags (reglas para activar funciones).
Puente: "para empezar solo necesitás una línea".
-->

---
layout: center
block: Cierre
minute: 19–20
---

# Empezá hoy con una línea

`pip install "aws-lambda-powertools"`

Y hay más: Event Handler, Parameters, Batch Processing, Parser y Feature Flags.

https://github.com/aws-powertools

<!--
Fuente: https://docs.aws.amazon.com/powertools/python/latest/getting-started/install/ (consultado 2026-12-20).
Cerrar con el link y abrir preguntas.
-->
