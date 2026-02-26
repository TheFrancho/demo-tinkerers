# Plan punta a punta — App de stock con CNN

## Fase 0 — Definición de negocio (1 semana)
- Objetivo: reducir quiebres y sobrestock.
- KPIs: Fill Rate, WAPE, Rotación, Días de inventario.
- Alcance inicial: top 50–200 SKUs de mayor impacto.

## Fase 1 — Datos (1–2 semanas)
- Fuentes mínimas:
  - Ventas históricas por día/semana, SKU, tienda.
  - Inventario histórico y stockout flags.
  - Precio, promociones, festivos.
- Calidad:
  - Detección de faltantes, outliers y cambios de catálogo.
  - Backfill y reglas de imputación.

## Fase 2 — Baselines (1 semana)
- Naive estacional (t-7 / t-4 semanas).
- Promedio móvil / ETS.
- Métricas: WAPE, MAE, sesgo por categoría.

## Fase 3 — Modelado CNN/TCN (2–3 semanas)
- Ventanas deslizantes por SKU.
- Features:
  - rezagos de demanda,
  - calendario,
  - promo/precio,
  - indicadores de quiebre.
- Entrenamiento por familias de producto.
- Validación temporal (time-based split).

## Fase 4 — Política de inventario (1 semana)
- Cálculo de ROP (reorder point):
  - `ROP = demanda_en_lead_time + safety_stock`
- Safety stock según variabilidad y nivel de servicio (ej. 95%).
- Simulación offline de decisiones históricas.

## Fase 5 — MVP app (2 semanas)
- Vista 1: riesgo de quiebre por SKU.
- Vista 2: recomendación de compra semanal.
- Vista 3: explicación simple (drivers: promo, estacionalidad, tendencia).

## Fase 6 — Piloto y mejora continua (4 semanas)
- Piloto en subconjunto de SKUs.
- Reentrenamiento semanal.
- Monitoreo de drift y precisión.

## Entregables del MVP
- Pipeline reproducible de datos.
- API/servicio de predicción.
- Dashboard operativo.
- Documento de operación (runbook).

