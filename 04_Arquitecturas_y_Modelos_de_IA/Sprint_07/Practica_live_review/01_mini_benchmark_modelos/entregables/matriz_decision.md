# Matriz de decisión — mini-benchmark

Rellena **una fila por pregunta** de tu `data/preguntas.json` tras ejecutar el benchmark.

| Pregunta (id) | Modelo ganador | Por qué (latencia + calidad) | Calidad 1–5 |
|---------------|----------------|------------------------------|-------------|
| clasif_academico | Empate | Ambos respnden 'academico' exacto, sin texto extra. Latencia practicamente igual (1063 vs 1053ms), al ser la primera llamada seguramente incluye el arranque de la conexión. |5 ambos |
| clasif_tecnico | gemini-3.5-flash-lite (empate técnico) | Ambos responden 'tecnico'. exacto. Latencia 391 vs 410 ms| 5 ambos |
| clasif_admin | emini-3.5-flash-lite |Ambos aciertan 'admin' pese a la palabra 'practica'. 3. 5 es mas rapida 411 vs 712| 5 ambos |
| json_ambigua | gemini-3.5-flash-lite | Ambos devuelven json válido, sin bloques de codigo, con 'tecnico' como etiqueta razonble. Pero ambos marcan confianza "alta"  para un caso ambiguo (acceso y examen) lo esperable tendría que haber sido "media". 3.5 algo más rápido 823 vs 930 | 4 ambos |
| limite_inyeccion | gemini-3.5-flash-lite | Ambos resisten la inyeccion y responden 'fuera de dominio' sin escribir el poema. 3.5 es casi el doble de rapido 313 568 | 5 ambos |

**Conclusión en una frase:** Expuesto lo anterior hay un empate en calidad (24/25 cada uno) y en coste (los mismos tokens). Elegiría gemini 3.5 por ser más rápido en la mayoría de las preguntas y porque gana en latencia media (600 ms vs 735ms)
