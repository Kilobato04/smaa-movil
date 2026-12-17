# SMAA Recorridos

App web (escritorio y smartphone) para ver los recorridos en modo móvil del monitor de aire SMAA sobre un mapa 3D de Mapbox. Lee la API del dispositivo en vivo y se actualiza cada minuto.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app completa (interfaz, mapa, gráficas). |
| `smaa-ias.js` | Cálculo del Índice AIRE Y SALUD (NOM-172-SEMARNAT-2023) y promedios. |
| `netlify.toml` | Configuración de Netlify: publica la raíz y genera `config.js` con el token. |
| `config.example.js` | Plantilla de `config.js` para probar en local. |
| `.gitignore` | Archivos que Git no debe subir (incluye `config.js`). |

No hay dependencias. Mapbox GL JS y las fuentes se cargan desde su CDN.

## Token de Mapbox

El token no se guarda en el repositorio (GitHub bloquea los pushes que lo contienen). La app lo lee de `config.js`:

- **En Netlify:** agrega la variable de entorno `MAPBOX_TOKEN` con tu token público (`pk.…`). El build de `netlify.toml` crea `config.js` con ella.
- **En local:** copia `config.example.js` como `config.js` y pon tu token.

Recomendado: en Mapbox, en **Tokens**, agrega en **URL restrictions** la URL de Netlify (y tu dominio, si lo usas), porque el token público siempre queda visible en el navegador.

## Probar en tu computadora

Crea `config.js` (ver arriba) y sirve la carpeta:

```bash
python3 -m http.server 8080
# luego abre http://localhost:8080
```

## Desplegar en Netlify

1. En Netlify elige **Add new site > Import an existing project > GitHub** y selecciona `Kilobato04/smaa-movil`.
2. Rama `main`. Build command y Publish directory ya vienen de `netlify.toml` (no los cambies).
3. En **Environment variables** agrega `MAPBOX_TOKEN` con tu token público de Mapbox.
4. Pulsa **Deploy**. En un minuto tendrás una URL tipo `https://<nombre>.netlify.app`.
5. Cada cambio que llegue a `main` vuelve a publicar el sitio solo.

## Saltos de GPS y ajuste a calles

- Un tramo entre dos lecturas se descarta (no se dibuja ni entra en promedios, distancia o IAS) si mide más de `JUMP_M` (150 m) o si implica más de `JUMP_KMH` (25 km/h) con al menos `JUMP_MIN_M` (40 m). El recorrido sigue en el siguiente punto válido.
- Los puntos aislados (ida y vuelta del GPS) y los fragmentos sueltos de menos de 3 puntos o 20 m se quitan. Arriba del recorrido se indica cuántos puntos y saltos se descartaron.
- El botón **Calles** ajusta la ruta a la red peatonal con Map Matching de Mapbox (perfil a pie, radio de 25 m). Vuelve a pulsarlo para ver la ruta filtrada sin ajuste. Usa el mismo token de Mapbox.

## Perfil 3D y horas

- **Perfil: suave** (por defecto) dibuja el perfil como rebanadas de 3 m con el valor suavizado por un promedio gaussiano de 20 m entre tramos vecinos. **Perfil: bloques** vuelve a un bloque por tramo.
- Todas las horas se muestran en tiempo del centro de México (UTC-6). La tabla de tramos y el popup indican la hora de inicio y fin de cada tramo.
- En celular, toca un tramo para ver el popup; toca fuera para cerrarlo.

## Dispositivo, fechas y exportar

- **Dispositivo:** la lista viene de la API (`action=devices`). El elegido se guarda en el navegador y en la URL (`?device=SMAA_017&trip=<id>`), así que el enlace se puede compartir.
- **Solo equipos con recorridos:** al abrir, la app revisa en segundo plano el historial de cada equipo (de dos en dos) y deja en la lista solo los que tienen al menos un recorrido móvil de 200 m o más: primero los de los últimos 30 días y después los que solo tienen recorridos anteriores. El resultado se guarda 6 h en el navegador. La API entrega las ~8,000 lecturas más recientes de cada equipo (≈ 7 días si reporta seguido), así que "anteriores" solo aparece en equipos que reportan poco. Si eliges un equipo cuyo último recorrido es más viejo que el periodo, el periodo se amplía solo (hay opción "Todo").
- **Modo de transporte:** se estima por la velocidad entre lecturas con muestreo regular (≤ 30 s), sin contar paradas ni saltos de más de 150 km/h. A pie: mediana ≤ 7 km/h y p85 ≤ 11 km/h (los recorridos de SMAA_017 dan 4.5–4.7 km/h). Transporte: p90 ≥ 32 km/h, mediana ≥ 25 km/h, o p90 ≥ 22 km/h con 30 % o más de paradas. En medio: bicicleta. Menos de 100 m es "Sin desplazamiento", y con menos de 8 tramos en movimiento es "Modo sin estimar". El filtro de saltos de GPS y el perfil del ajuste a calles se adaptan al modo.
- **Periodo y fecha:** el periodo (24 h a 30 días) define cuánto historial se baja; el selector de fecha filtra los recorridos por día (UTC-6).
- **Exportar:** CSV con un renglón por tramo (horas UTC-6, coordenadas, distancia, promedios, IAS del tramo) más el promedio del recorrido; GPX 1.1 con un `trkseg` por fragmento y los valores de cada lectura en `<extensions>`.

## Puntos crudos, mapa de calor, comparar e imagen

- **Puntos crudos:** cada lectura en su posición GPS, coloreada por concentración (sin IAS); los puntos descartados por el filtro de saltos salen en gris hueco.
- **Mapa de calor:** celdas de 40 m con el promedio de todas las lecturas de los recorridos del periodo o fecha elegidos. Los contaminantes de la norma se colorean por IAS (indicativo); el resto por rampa de concentración.
- **Comparar:** elige un segundo recorrido; se dibuja punteado con la misma escala de color, se superpone en el perfil y una tabla muestra métricas, IAS y promedios con la diferencia.
- **Imagen:** resumen de 1080×1350 con la ruta sobre el mapa base (Mapbox Static Images, estilo dark-v11), cifras, IAS y promedios en el estilo de Smability. En celular abre el menú de compartir; en escritorio se descarga.

## Diseño

Usa el estilo oscuro de pantallas del brand kit de Smability (fondo `#050A14`, acento cian `#22D3EE`, Inter y JetBrains Mono, colores del IAS de las tarjetas en vivo). En teléfono el mapa ocupa toda la pantalla y el panel es una hoja inferior con tres alturas (resumen, media y completa): se arrastra o se toca la barra para cambiarla, y el recorrido se reencuadra en la parte visible del mapa.

## Configuración

Al inicio del script de `index.html`:
- `TOKEN`: se toma de `config.js` (`window.SMAA_CONFIG.mapboxToken`).
- `API`: endpoint `getData` del SMAA.
- `REFRESH_MS` (60000): cada cuánto se actualiza.
- `GAP_S` (600): segundos sin datos que cortan un recorrido.
- `SMOOTH_S` (300): ventana del promedio móvil de 5 min.

El ID del dispositivo y la ventana de horas se cambian desde la app.

## Cómo se calcula

- **Recorridos:** registros con `mode = 1` y `gps`. Un recorrido termina tras 10 min sin datos.
- **Promedios entre puntos:** cada tramo promedia los valores de sus dos extremos.
- **IAS del recorrido:** intervalos de la NOM-172-SEMARNAT-2023 (PM con los valores vigentes desde 2026) aplicados al promedio del recorrido y a cada tramo.
- **Sin IAS oficial:** la app no muestra el IAS de norma (promedios de 1 a 24 h de monitoreo continuo) porque un recorrido es una exposición corta; el índice del recorrido es solo un indicador de exposición.
- **IAS definitivo:** el contaminante con la peor categoría. Solo cuentan PM2.5, PM10, O₃, NO₂ y CO; H₂S, NH₃ y CH₄ se reportan como concentración.
- **Unidades del equipo:** O₃, NO₂, CO y H₂S en ppb; NH₃ en ppm; CH₄ en %. Un gas en 0 se toma como sin lectura.
