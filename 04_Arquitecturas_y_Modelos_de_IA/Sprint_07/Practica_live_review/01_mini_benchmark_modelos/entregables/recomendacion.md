# Recomendación — mini-benchmark

## Caso de uso
Clasificador de consultas de alumnos de un bootcamp de IA. Cada mensaje se etiqueta con una lista cerrada (`academico`, `tecnico`, `admin`, o `fuera_de_dominio` si no es una consulta del bootcamp) para enrutarlo automáticamente al equipo correcto. La salida debe ser exacta y fácil de procesar por código.

## Modelo para producción
**gemini-3.5-flash-lite.** Ambos modelos acertaron las 5 preguntas, respetaron el formato (etiqueta exacta y JSON válido) y resistieron la inyección de instrucciones. Con la calidad empatada y el mismo consumo de tokens, el desempate es la latencia: 3.5 fue más rápido en 4 de 5 preguntas y su media fue 600 ms frente a ~735 ms de 3.1.

## Trade-off
En calidad no renunciamos a nada frente a 3.1, pero la ventaja de latencia es modesta y se basa en una sola ejecución por pregunta, así que parte puede ser ruido de red. Además, el dataset resultó "fácil": ambos modelos sacan casi la máxima nota, de modo que el benchmark no permite distinguir su calidad. Si 3.1 fuera más barato o más estable en producción, también sería una opción válida.

## Riesgo o condición
- **Confianza mal calibrada:** en el caso ambiguo ambos modelos dijeron confianza "alta". Si se usa la confianza para decidir cuándo pasar el mensaje a una persona, no es fiable sin más pruebas.
- **Condición para pasar a producción:** ampliar el dataset con más casos ambiguos y adversariales, repetir cada pregunta varias veces para medir latencia media y variabilidad, y validar por código que la respuesta es una etiqueta permitida o un JSON válido (si no, reintentar o enviar a revisión humana).

## ¿Qué pasaría si duplicáramos el tráfico?
Cada clasificación consume unos 150–215 tokens, casi todos de entrada (el prompt con las instrucciones), y solo 1–35 de salida. Duplicar el tráfico duplicaría el consumo de tokens de forma lineal; el coste viene sobre todo de la entrada, así que acortar el prompt del sistema sería la palanca principal de ahorro. También habría que vigilar los límites de peticiones por minuto de la API (errores 429).