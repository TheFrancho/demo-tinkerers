# Demo Tinkerers — CNN para problema de stock

Este repositorio contiene un research inicial y una maqueta técnica para construir una app de apoyo a decisiones de inventario usando redes neuronales convolucionales (CNN/TCN) para forecasting de demanda.

## Objetivo
Construir una base sólida para predecir demanda futura por SKU/tienda y convertirla en recomendaciones de reposición.

## Contenido
- `docs/research-cnn-stock.md`: 5 artículos clave + implicaciones prácticas.
- `docs/plan-end-to-end.md`: plan de ejecución punta a punta.
- `docs/product-blueprint.md`: maqueta funcional/técnica del MVP.
- `src/`: estructura base de código para futura implementación.

## Enfoque propuesto
1. Forecast de demanda (1–8 semanas) con baseline estadístico y modelo CNN/TCN.
2. Conversión de forecast a política de inventario (ROP + stock de seguridad).
3. Tablero operativo para compras y alertas de quiebre/sobrestock.

## Próximos pasos rápidos
- Cargar datos históricos por SKU (ventas, precio, promociones, stockouts).
- Implementar baseline naive/ETS.
- Implementar TCN como primer modelo CNN para series temporales.
- Medir WAPE por categoría y servicio (% fill rate).

