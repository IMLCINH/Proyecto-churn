# Proyecto 1 - Predicción de Churn | Python, Pandas, Scikit-learn

Analicé 1.000 clientes de una empresa de telefonía para predecir qué clientes se van a ir.

## Hallazgos
- Los clientes que se van llevan menos tiempo: 25,5 meses vs 32,2 meses
- Y pagan más: 75,2€ vs 67,4€

## Modelos probados
- Árbol de Decisión: 69,5% de precisión
- Random Forest: 70,0% de precisión (mejor modelo)
- Random Forest con 4 variables: 66% - empeoró por ruido, descartado

## Variable más importante
Factura mensual con un 42,9% de importancia.

## Conclusión
Para retener clientes, hay que actuar sobre los clientes nuevos que pagan mucho, no sobre la permanencia.
