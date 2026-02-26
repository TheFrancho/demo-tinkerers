# Maqueta (blueprint) del MVP

## 1. Arquitectura propuesta
- Ingesta: CSV/ERP export diario.
- Procesamiento: normalización + features temporales.
- Model serving: modelo TCN serializado.
- Reglas de inventario: cálculo ROP/safety stock.
- Frontend: dashboard web sencillo.

## 2. Módulos
- `data_pipeline`: carga, limpieza y feature engineering.
- `forecasting`: entrenamiento/inferencia.
- `inventory_policy`: recomendaciones de compra.
- `monitoring`: métricas y alertas.

## 3. Flujo semanal
1. Actualizar datos.
2. Reentrenar (o inferir) modelo.
3. Generar forecast por SKU para próximas N semanas.
4. Calcular sugerencias de compra.
5. Validación humana y ejecución.

## 4. Criterios de éxito
- Reducción de quiebres > 15%.
- Reducción de sobrestock > 10%.
- Error WAPE mejor que baseline en SKUs A.

## 5. Riesgos
- Datos incompletos de stockout.
- Cambios de surtido frecuentes.
- Sesgo por promociones no registradas.

## 6. Backlog técnico inicial
- [ ] Script de validación de datos.
- [ ] Entrenamiento baseline + TCN.
- [ ] Cálculo de ROP por SKU.
- [ ] API de predicción (`/forecast`, `/replenishment`).
- [ ] Dashboard de alertas.

