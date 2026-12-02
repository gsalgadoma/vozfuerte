# VozFuerte · feedback visual de voz

Web para dar **feedback visual en tiempo real** y **registrar sesiones** de terapia de intensidad vocal (p. ej., programas tipo LSVT LOUD®) con el micrófono del computador, tablet o celular.

**Web:** https://gsalgadoma.github.io/vozfuerte/ (requiere GitHub Pages activado: *Settings → Pages → Deploy from a branch → `main` / root*).

## Feedback en pantalla
- **Intensidad (dB):** medidor vertical con zona objetivo verde, ámbar «más fuerte», rojo «fuerte sin gritar» y retención de pico.
- **Frecuencia fundamental (F0):** en Hz y nota musical con octava (algoritmo YIN, 60–1000 Hz).
- **Tiempo de fonación:** anillo de progreso hacia la meta (/a/: configurable; agudo y grave: 5 s).
- Gráficos de los últimos 10 s de intensidad y F0.
- **Modo paciente:** oculta los controles y deja el feedback en grande (y la frase a leer en Tarea 3).

## Estructura de la sesión
| Pestaña | Qué registra |
|---|---|
| Sesión | Paciente, sesión # (1–16 y mantenimiento), fecha, hora, horario de medicación, distancia micrófono–boca, frases funcionales del paciente y plan orientativo por semana |
| 1 · /a/ sostenida | Hasta 15 intentos: segundos y dB; promedio diario y rango |
| 2 · Tono agudo / grave | Hasta 15 intentos cada uno: F0 máx (p95) / mín (p5) en Hz y nota; promedios y rango en semitonos |
| 3 · Frases funcionales | 10 frases × 5 series: dB por frase; avanza sola a la siguiente frase |
| Jerarquía | Palabras/frases → oraciones → lectura → conversación; dB por nivel |
| Espontáneo | dB en preguntas espontáneas, sin indicación de volumen |
| Resumen | Tabla de la sesión, esfuerzo percibido (1–10), indicaciones de volumen y tono (máximo/moderado/mínimo/ninguna), comentarios, progreso entre sesiones, hoja imprimible y CSV |

Cada emisión se registra automáticamente al terminar. Tras cada intento aparece una pregunta de sondeo para el paciente.

## Calibración (recomendada)
1. *Sesión → Ajustes → Medir ruido* (3 s de silencio): fija el umbral de detección de voz.
2. *Calibración con sonómetro*: sonómetro y micrófono a la misma distancia de la boca, /a/ estable, ingresar la lectura y calibrar.

Sin calibración los dB son relativos (dBFS + offset). Usa siempre el mismo micrófono y la misma distancia.

## Datos y privacidad
El audio se procesa solo en el dispositivo; no se graba ni se envía a ningún servidor. Las sesiones se guardan en el navegador (localStorage); usa *Exportar respaldo (JSON)* para cambiar de equipo.

> Herramienta de apoyo clínico; no es un dispositivo médico ni está afiliada a LSVT Global. LSVT LOUD® es marca de su respectivo titular.
