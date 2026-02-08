# 📈Clasificación de Tickers por Robustez de la Tendencia (ADX)

## 📌Descripción

Este insight clasifica los tickers según la fuerza y confiabilidad de su tendencia actual utilizando el indicador técnico ADX (Average Directional Index) con período de 14 sesiones.

El objetivo es diferenciar activos con tendencias fuertes y sostenibles de aquellos que se encuentran en rangos laterales, facilitando el screening para estrategias de trend following o range trading.

## 🧠Lógica del Insight

El ADX mide la fuerza de una tendencia, independientemente de su dirección:
- Valores altos → tendencia fuerte (alcista o bajista)
- Valores bajos → ausencia de tendencia (mercado lateral)

En este análisis, cada ticker es clasificado según su valor de ADX(14) más reciente.

## 🏷️Clasificación de Tendencias

- +DX (14)	Clasificación	Interpretación
- > 40	Tendencia Muy Fuerte	Tendencia sólida y confiable
- 25 – 40	Tendencia Fuerte	Tendencia clara, apta para seguimiento
- 20 – 25	Tendencia Emergente / Débil	Inicio de posible tendencia
- < 20	Rango Lateral	Mercado sin tendencia, trading de rango

## 🗂️Estructura de Datos

Tablas utilizadas:
- tickers
- ticker_id
- nombre_empresa
- sector
- indicadores_tecnicos
- ticker_id
- fecha
- adx_14

## 🎯Casos de Uso

📊 Screening de activos con tendencia fuerte

🧭 Selección de instrumentos para estrategias trend following

🔄 Identificación de activos aptos para trading en rango

🧠 Análisis de estado técnico general del mercado

🏦 Apoyo a decisiones de rotación sectorial

## ⚠️Consideraciones

El ADX no indica dirección, solo fuerza de la tendencia

Se recomienda complementar con:
- +DI / –DI
- Medias móviles
- Price action

Los umbrales pueden ajustarse según:
- Marco temporal
- Tipo de activo
- Volatilidad del mercado

## 🚀Posibles Extensiones

- Agregar dirección de la tendencia (+DI vs –DI)
- Histórico de cambios de clasificación
- Filtros por sector o capitalización
- Alertas cuando un activo pasa de Rango a Tendencia Fuerte
