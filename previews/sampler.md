---
theme: default
title: "Lambda en producción sin reinventar la rueda"
colorSchema: auto
fonts:
  sans: Inter
  mono: JetBrains Mono
htmlAttrs:
  lang: es
routerMode: hash
layout: cover
---

# Lambda en producción sin reinventar la rueda

Powertools for AWS Lambda: la caja de herramientas para logs, trazas y métricas.

---
layout: kicker
kicker: "Herramientas"
analogy: "Caja de herramientas"
analogyLabel: "analogía"
---

# Cada herramienta se apoya en un servicio de AWS

<ServiceGrid :services="[
  { icon: 'AWS-X-Ray', name: 'AWS X-Ray', role: 'Tracer · trazas', accent: true },
  { icon: 'Amazon-CloudWatch', name: 'Amazon CloudWatch', role: 'Metrics · métricas' },
  { icon: 'Amazon-DynamoDB', name: 'Amazon DynamoDB', role: 'Idempotency · estado' },
]" />

---
layout: kicker
kicker: "Herramienta 3/4 · Metrics"
---

# Metrics publica métricas sin llamar a la API de CloudWatch

<AwsDiagram name="metrics" />
