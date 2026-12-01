# VozFuerte · feedback visual de voz

Web para dar **feedback visual en tiempo real** durante la terapia de intensidad vocal (p. ej., programas tipo LSVT LOUD®), usando el micrófono del computador, tablet o celular.

**Qué muestra**

- **Intensidad (dB)** con medidor vertical, zona objetivo en verde, alerta en rojo si se supera el límite superior (fuerte sin gritar) y retención de pico.
- **Frecuencia fundamental (F0)** en Hz y nota musical (algoritmo YIN, 60–1000 Hz).
- **Tiempo de fonación** con anillo de progreso hacia la meta (p. ej., 15 s) y récord de la sesión.
- Gráficos de los últimos 10 s de intensidad y F0.
- **Registro automático de intentos**: cada fonación queda registrada con duración, dB medio y máximo, % del tiempo en zona objetivo, F0 media, F0 p5–p95 y rango en semitonos. Se exporta a **CSV** (abre directo en Excel).
- Tareas: vocal /a/ sostenida, glissando ascendente, glissando descendente y frases/habla funcional.
- **Modo paciente**: oculta los controles y deja sólo el feedback en grande.

**Calibración (recomendada)**

1. Ajustes → *Medir ruido*: 3 s de silencio; fija el umbral de detección de voz 10 dB sobre el ruido.
2. Ajustes → *Calibración con sonómetro*: sonómetro a la misma distancia que el micrófono (p. ej., 30 cm), el paciente sostiene una /a/ estable, se ingresa la lectura y se presiona *Calibrar*.

Sin calibración los dB son relativos (dBFS + offset): sirven para comparar dentro de la sesión con el mismo equipo y la misma distancia. La calibración queda guardada en el navegador.

**Privacidad**: el audio se procesa sólo en el dispositivo; no se graba ni se envía a ningún servidor.

**Publicar con GitHub Pages**: *Settings → Pages → Deploy from a branch → `main` / root*. El micrófono requiere https, que GitHub Pages ya entrega.

> Herramienta de apoyo clínico; no es un dispositivo médico ni está afiliada a LSVT Global. LSVT LOUD® es marca de su respectivo titular.
