# Actualización 12-12-2026: armas, cajas y economía

Base: el `index.html` que subió ATESEG (no la copia anterior del proyecto). Respaldo de la copia anterior: `index.respaldo-2026-12-11.html`.

## Partículas (quitadas)
- Polvo blanco flotando en el lobby y el arsenal.
- Nieve, brasas y polvo flotando en los 7 mapas (se conservan las luces que parpadean).
- Bolitas grises o rojas que aparecían al disparar. Ahora un tiro a la pared deja una marca de bala plana que desaparece en unos 6 s. Un tiro a un jugador solo muestra el marcador de acierto.

## Armas (apariencia)
- Nuevo reflejo de estudio (caja de luz arriba, tiras de luz a los lados y un acento dorado), así el metal se ve como metal.
- Acabados nuevos: el acabado Estándar pasa a ser nitruro grafito, el cañón y las piezas de acero son más brillantes, y el polímero y el latón están ajustados.
- Primera persona: luz más direccional (antes era plana y se veía como plástico).
- Arsenal: luces de estudio propias (principal, contraluz dorado y relleno frío). Las pistolas y los subfusiles ya no salen gigantes.

## Cajas (apariencia)
- Estuche rígido nuevo dibujado por código: tapa con asa, franja del color de la caja, cierres, esquineras, placa hexagonal con el emblema y sombra.
- Herrajes plateados en las cajas Básicas y Especialistas, y dorados en Premium, Limitadas y Premios.
- Tarjeta con etiqueta de nivel y precio con moneda.

## Tienda y economía (reorganizadas)
- La tienda está dividida por niveles: Básicas, Especialistas, Premium, Edición limitada, Premios y Del creador. Dentro de cada nivel las cajas van de la más barata a la más cara.
- Precios nuevos (el dueño puede cambiarlos en ♛ DUEÑO › Precios y comisiones):

| Caja | Antes | Ahora | Por qué |
|---|---|---|---|
| Suministro | 500 | 600 | Su valor medio (~960) era casi el doble del precio |
| Naturaleza | 650 | 650 | |
| Fade | 750 | 700 | Mismo contenido que Naturaleza |
| Cuchillo Misterioso | 2800 | 1500 | No tiene ★ y su valor medio es ~1640 |
| Guantera | 1800 | 1800 | |
| Filos | 2200 | 2200 | |
| Joyas | 3500 | 3500 | |
| Imperial (solo míticas) | 2500 | 9000 | Daba una mítica (~12 000) por 2500 |
| Torneo (500 cajas, míticas) | 5000 | 9000 | Ídem |
| Obsidiana (999 cajas) | 5999 | 5999 | |

- Recompensas por partida: +20 por baja (antes 15), +5 por tiro a la cabeza (nuevo), +250 por victoria (antes 200), +80 por derrota (antes 60), +400 por la primera victoria del día (nuevo). Siguen +250 por subir de nivel y una caja gratis cada 5 victorias.
- La tienda muestra el recuadro «Cómo ganar créditos» y cada ficha de caja muestra su valor medio de referencia.
- El dueño puede editar todas las recompensas en ♛ DUEÑO › Economía › «Recompensas en créditos» (`DB.econCfg`, se guarda en la nube).

## Firestore
- No se cambiaron las reglas. `econCfg` va dentro de `world/state`, que las reglas ya permiten.

## Segunda tanda (mismo día)
- **Racha de victorias:** con 2 victorias seguidas lo que ganas en la partida se multiplica ×2, con 3 ×1.5 y con 4 o más ×1.25 (el bono de la primera victoria del día no se multiplica). Lo puedes cambiar en ♛ DUEÑO › Economía.
- **Gráficos del mercado (plano cartesiano):** hay tres: historial de precio de una skin (tiempo frente a precio, con el mínimo en venta y la mejor oferta), ventas del servidor (tiempo frente a precio en escala logarítmica, con un color por rareza) y oferta frente a demanda por rareza (barras). Al pasar el cursor por un punto o una barra se ven los datos. Cada venta guarda su precio en `DB.market.hist` (las últimas 24 de cada skin).
- **Liga de bots:** son 24 bots (lo puedes cambiar a entre 0 y 40) que juegan entre ellos cada 15 minutos (puedes cambiarlo) y suben o bajan de MMR. En la CLASIFICACIÓN aparecen con la etiqueta BOT. No cobran premios mensuales ni de torneo: los premios se reparten por el puesto entre personas. En cada jornada también compran en el mercado, lo que mueve los precios y llena los gráficos. Se configuran en ♛ DUEÑO › Torneos y clanes.
- **Torneos 1 vs 1 con bots:** solo el dueño ve los botones «+ Bot» y «Llenar con bots». Los duelos entre dos bots se resuelven solos. Un duelo entre una persona y un bot lo sigue marcando el dueño.
- Firestore: las reglas no cambian.

## Tercera tanda: armas
- Todas las piezas extruidas tienen ahora esquinas redondeadas (filletPath) y las cajas redondeadas tienen cantos más suaves. Ya no se ven como polígonos rectos.
- Acabado Estándar «de fábrica» distinto para cada arma (factoryFinish):
  - Pistola: corredera de acero inoxidable.
  - Revólver: acero inoxidable con cachas de nogal.
  - Subfusil: madera y acero pavonado.
  - Escopeta: corredera y empuñadura de nogal.
  - Francotirador: compuesto oliva.
  - Antimaterial: compuesto arena.
  - DMR: arena.
  - Ametralladora: caja de munición oliva.
  - Fusil: polímero negro.
- Son modelos propios con proporciones de armas reales. No se usan archivos ni modelos de Counter-Strike ni de Valve.
- Las skins compradas se ven igual que antes, aunque también ganan los contornos redondeados.

## Cuarta tanda: ventanas centradas
- La animación de entrada de paneles (panelIn) dejaba `transform:none` y anulaba el `translateX(-50%)` que centraba las ventanas. Ahora `.drawer` se centra con `left:0; right:0; margin:auto` (sin transform) y entra con su propia animación `drawerIn`. Afecta a Clasificación y a todas las ventanas grandes.
- Comprobado a 1280, 1920 y 2560 px de ancho: márgenes iguales a ambos lados.
