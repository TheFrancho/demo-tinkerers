# Research rápido: CNN aplicadas a forecasting para inventario

> Nota: selección práctica de papers fundacionales y cercanos al caso de predicción de demanda en retail.

## 1) Borovykh et al. (2017)
**Conditional Time Series Forecasting with Convolutional Neural Networks**  
ArXiv: https://arxiv.org/abs/1703.04691

**Aporte clave:** muestra que CNN dilatadas pueden modelar dependencias temporales largas en series.

**Por qué sirve para stock:** permite capturar patrones locales (promociones, fines de semana) y globales (estacionalidad) con menor costo de entrenamiento que RNN profundas.

---

## 2) Bai, Kolter & Koltun (2018)
**An Empirical Evaluation of Generic Convolutional and Recurrent Networks for Sequence Modeling**  
ArXiv: https://arxiv.org/abs/1803.01271

**Aporte clave:** evidencia fuerte de que TCN (Temporal Convolutional Networks) compite o supera RNN/LSTM en varias tareas secuenciales.

**Por qué sirve para stock:** respalda usar TCN como baseline deep-learning robusto para forecasting por SKU-tienda.

---

## 3) van den Oord et al. (2016)
**WaveNet: A Generative Model for Raw Audio**  
ArXiv: https://arxiv.org/abs/1609.03499

**Aporte clave:** populariza convoluciones causales dilatadas, arquitectura base adoptada luego en forecasting temporal.

**Por qué sirve para stock:** inspira diseños de redes que no "ven el futuro" (causalidad), requisito crítico en predicción operativa.

---

## 4) Lai et al. (2018)
**Modeling Long- and Short-Term Temporal Patterns with Deep Neural Networks (LSTNet)**  
ArXiv: https://arxiv.org/abs/1703.07015

**Aporte clave:** combina CNN para patrones locales + componentes para patrones de largo plazo en series multivariadas.

**Por qué sirve para stock:** útil cuando hay variables exógenas (precio, promo, clima, festivos) que afectan demanda.

---

## 5) Salinas et al. (2020)
**DeepAR: Probabilistic Forecasting with Autoregressive Recurrent Networks**  
ArXiv: https://arxiv.org/abs/1704.04110

**Aporte clave:** aunque no es CNN, define estándar práctico para forecast probabilístico en negocio (intervalos de confianza).

**Por qué sirve para stock:** inventario necesita incertidumbre (P50/P90), no solo punto estimado. Es benchmark recomendado para comparar con TCN.

---

## Conclusión práctica
Para tu caso (tienda familiar), una estrategia realista es:
1. Baseline clásico (naive estacional + promedio móvil/ETS).  
2. TCN como modelo CNN principal.  
3. Comparación contra DeepAR/N-BEATS para validar ganancia real.  
4. Decisiones de reorden basadas en forecast probabilístico + nivel de servicio objetivo.

