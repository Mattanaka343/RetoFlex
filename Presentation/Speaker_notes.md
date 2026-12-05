# Notas del orador

## 1. Análisis de tiempos de paro y clasificación de dispositivos

Dos partes: primero el análisis exploratorio, que es la parte principal, y después los modelos que asignan un dispositivo a cada descripción de trabajo.

## 2. Seis problemas en los datos

Ticket no sirve para contar incidentes, así que cada fila es un incidente. El Downtime en texto se fuerza a número y esa fila se elimina. El código 0 significa sin clasificar; no lo tratamos como vacío. Los vacíos de las columnas categóricas se marcan como Desconocido y los atípicos (9.9%, regla IQR) se marcan pero no se borran: un paro largo es información real.

## 3. Downtime: muchos paros cortos, pocos muy largos

La media es 2.6 veces la mediana: unos cuantos paros largos arrastran el promedio. Se usa log(1+x) para ver la forma real; solo 6 paros superan 30 días y el máximo es 67.8 días. Por eso los atípicos se marcan pero no se eliminan.

## 4. Razón y tipo de falla

El “0” en ISSUE suma 1,756 días, 17.1% del downtime total: es el mayor bloque individual. Entre las fallas clasificadas, la eléctrica lidera con 12.7%.

## 5. El downtime está repartido, no concentrado

No se cumple el 80/20: se necesitan 55 de 92 equipos (60%) y 35 de 95 categorías de falla. Los 10 equipos con más downtime suman solo 25.8%. El Top 1 de falla es la categoría “0”, sin clasificar. Porcentajes sobre 10,264 días de downtime.

## 6. Tendencia semanal, 2025 a 2026

Por semana: 123 tickets en 2025 y 112 en 2026; 137 días de downtime en 2025 y 93 en 2026. La mediana semanal es 113 días y el máximo 270. La baja puede ser mejora real o un cambio en el registro; el EDA no distingue entre ambas. La caída a cero es la semana del 4 de enero de 2026, sin registros: probablemente un hueco de captura.

## 7. Hallazgos clave

Cola larga: asimetría de 11.5. Repartido: el mayor equipo, Las Vegas, aporta solo 4.6%. Sin clasificar: además 31% del downtime no tiene subsistema. Diferencias reales: Kruskal-Wallis; con tantos datos casi todo sale significativo, lo importante es que no es azar. Baja en 2026: no sabemos si es mejora real o un cambio en el registro. Ráfagas: el tiempo entre tickets no sigue una exponencial; la disponibilidad estimada llega a 36.7% en el peor equipo (Ahualulco).

## 8. Mejor modelo: TF-IDF + Random Forest

Se compararon dos representaciones del texto (embeddings Nomic y TF-IDF) con dos clasificadores (SVC y Random Forest), con separación 80/20 estratificada y validación cruzada de 5 folds. TF-IDF + RF lidera en CV, accuracy, recall y F1 de prueba; Nomic + RF queda a 0.006 de F1. Con SVC, TF-IDF supera a Nomic por 0.06. Hipótesis, no probada: pesa más el vocabulario técnico exacto que la semántica. La accuracy (0.70 a 0.73) es mayor que el F1 macro (0.67): las clases frecuentes se aprenden mejor que las raras.

## 9. Jerarquía por frecuencia de clase

Como el Enfoque 1 no fue del todo bueno, probamos una jerarquía: un clasificador para las 4 clases de más de 100 ejemplos, otro para las 31 de 21 a 100, otro para las 42 de 10 a 20, y coincidencia exacta de texto para las 208 clases con menos de 10. Antes aplicamos stemming en español. El mejor resultado es la jerarquía con búsqueda de hiperparámetros: F1 macro de 0.659, con prácticamente la misma accuracy que el modelo plano (0.7234 contra 0.7245). SMOTE sube el F1 pero baja la accuracy a 0.588. Este enfoque cubre las 285 clases y usa otro conjunto de prueba que el Enfoque 1 (que usa 87 clases).

## 10. Qué sigue

Del EDA: el downtime tiene cola larga y está repartido; el correctivo pesa 70%. De los modelos: TF-IDF supera a los embeddings; el Enfoque 1 sobreajusta mucho; el Enfoque 2 cubre todas las clases con una jerarquía. Siguientes pasos: usar el modelo para clasificar el bloque sin clasificar, regularizar Random Forest, revisar la matriz de confusión por dispositivo, juntar clases raras o conseguir más datos, y validar el Enfoque 2 con validación cruzada. Cierre: sin buena clasificación en origen, tanto el análisis de causas como los modelos trabajan con una parte incompleta de los datos (solo 4,211 de 10,167 filas se usaron para entrenar).
