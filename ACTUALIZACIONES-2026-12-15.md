# Actualizaciones 2026-12-15: estilo robótico y galáctico

Respaldo previo: `index.respaldo-2026-12-15-pre-robot-galaxia.html`. Capturas: `capturas/v1215/`.

## Cajas nuevas (Tienda › Premium)
- **Caja Mecha** (5200, id `mecha`): 12 skins `mc_*` con blindaje, paneles, núcleos que brillan y franjas de peligro. Incluye 2 cuchillos (táctico, esqueleto) y guantes deportivos.
- **Caja Nebulosa** (5200, id `nebulosa`): 12 skins `nb_*` con nebulosas, galaxias, estrellas y planetas, acabado brillante. Incluye 2 cuchillos (mariposa, gancho) y guantes de explorador.
- Estampados nuevos: `mecha`, `hexcore`, `nebula`, `galaxy` (dibujados por código, sin imágenes externas).

## Banners animados
- Reactor Mecha (MÍTICA), Escáner Táctico (LEGENDARIA), Nebulosa Viva (MÍTICA), Salto Hiperespacial (LEGENDARIA).

## Marcos animados
- Engranaje Mecha (MÍTICA, engranaje que gira), Visor Cibernético (LEGENDARIA), Órbita Planetaria (MÍTICA, planetas en órbita), Cometa (LEGENDARIA).

## Logros (9)
- Robóticos: Ensamblaje (3 skins Mecha), Ensamblaje Total (8 skins Mecha), Precisión de Máquina (1.500 aciertos), Protocolo Exterminio (2.500 bajas).
- Galácticos: Polvo de Estrellas (3 skins Nebulosa), Constelación Completa (8 skins Nebulosa), Viajero Estelar (500 partidas), Supernova (racha de 20), Horizonte de Sucesos (nivel 100).
- Medallas nuevas: tuerca hexagonal con núcleo (robóticas) y planeta con anillo (galácticas).

# Más ganas de jugar (2026-12-15, 2ª tanda)

Respaldo previo: `index.respaldo-2026-12-15-pre-constancia.html`.

## Recompensa diaria (7 días con racha)
- Se abre sola la primera vez que entras cada día. También desde el panel del lobby (botón COBRAR / VER).
- Día 1: 500 créditos · Día 2: Caja de Suministro · Día 3: 800 créditos + 300 XP · Día 4: Caja Fade · Día 5: 1500 créditos · Día 6: Caja Mecha (alterna con Nebulosa cada semana) · Día 7: 3000 créditos + Caja Corona Dorada + banner **Fiel al Frente** (la 1ª vez; luego +1000 créditos).
- Si faltas un día, la racha vuelve al día 1. Datos en `P.daily`.

## Pase de Campaña (gratis, 30 niveles, se reinicia cada mes)
- Cada partida suma puntos iguales a la XP ganada. 800 puntos = 1 nivel (editable en DUEÑO › Economía, `passPP`).
- Premios por nivel: créditos, XP y cajas (Suministro, Fade, Filos, Guantera, Joyas, Mecha, Nebulosa, Oro Quebrado, Corona).
- Nivel 10: banner **Estandarte de Campaña** · Nivel 20: marco **Galones de Campaña** · Nivel 30: logro **Veterano de Campaña** + 2 Cajas Corona + 5000 créditos.
- Se ve arriba en RETOS, con «Reclamar todo». El punto rojo de RETOS cuenta también los niveles del pase por cobrar.

## Fin de semana
- Sábado y domingo: ×2 XP y puntos del pase (editable en DUEÑO › Economía, `weekend`). Aviso en el lobby y en el resumen de partida.

## Logros nuevos
- Siete de Siete (7 días seguidos), Constancia de Hierro (30 días seguidos), Veterano de Campaña (nivel 30 del pase).

## Lobby y fin de partida
- Panel nuevo a la derecha del lobby: recompensa diaria, nivel del pase y siguiente premio.
- El resumen de partida muestra los puntos del pase y avisa cuando subes de nivel.

# 20 skins, 3 cajas y límite de compra (2026-12-15, 3ª tanda)

Respaldo previo: `index.respaldo-2026-12-15-pre-3cajas.html`.

- **Caja Volcán** (3900, id `volcan`, 7 skins `vl_*`): roca con grietas de lava que brillan. Especial: cuchillo Cazador «Erupción».
- **Caja Tinta Roja** (3900, id `tinta`, 7 skins `tr_*`): pinceladas rojas y negras sobre papel o laca, con sello. Especial: cuchillo Mariposa «Trazo Rojo».
- **Caja Escarcha** (3900, id `escarcha`, 6 skins `es_*`): hielo cristalino, copos y grietas. Especial: guantes de explorador «Hielo Negro».
- Estampados nuevos `lava`, `ink`, `frost` (drawElemPattern), dibujados por código.
- **Límite de compra**: cada jugador puede comprar como máximo 500 cajas de cada tipo (`P.crateBought`). Se ve en la ficha de la caja («Compradas N / 500») y se cambia en DUEÑO › Economía (`buyLimit`). Las cajas ganadas (diaria, pase, premios) no cuentan.

# Rarezas mezcladas (2026-12-15, 4ª tanda)

Respaldo previo: `index.respaldo-2026-12-15-pre-rarezas.html`.

- **Todos los guantes y cuchillos son ★ ESPECIAL** (36 cambiados). Se conserva cuántos pueden salir en total (`supply`) según su rareza anterior. Los que cree el dueño también pasan a ★ al cargar.
- **Ninguna caja tiene solo Míticas**:
  - Caja Imperial: francotiradores de Épica a Mítica, cuchillos ★ y 3 piezas de joyería (Rara/Épica).
  - Caja de Torneo: Pro League de Rara a Mítica y cuchillo ★.
  - Caja Guantera y Caja Filos: guantes/cuchillos ★ más 6 armas de Rara a Mítica cada una.
- Probabilidades por rareza (iguales en todas las cajas): Rara 55,3 % · Épica 26,5 % · Legendaria 11,1 % · Mítica 4,4 % · ★ Especial 2,7 %.
- Después, a pedido del usuario («hazlas con todas»): «Cuchillo Misterioso» = cuchillo ★ o arma sorpresa de Rara a Mítica; Caja Mystic (premio) = Legendarias 61 %, Míticas 24 %, ★ 15 %.

# Mapas con lomas (2026-12-15, 5ª tanda)

Respaldo previo: `index.respaldo-2026-12-15-pre-lomas.html`. Capturas: `capturas/mapas/dunas-rojas-*.jpg`, `monte-nevado-*.jpg`.

- **Dunas Rojas** (desierto al atardecer): una duna larga en el centro y otras alrededor, de hasta ~5,5 m. Rocas y arbustos secos.
- **Monte Nevado** (nieve): un cerro central de ~6 m y colinas a los lados. Pinos con colisión en el tronco y rocas.
- Relieve real: `MAPS[k].hills` + `terrainH(x, z)`. El jugador y los bots suben y bajan las lomas (`groundAt`). Las cajas se apoyan sobre el terreno. Una malla invisible del relieve bloquea balas y visión, así que las lomas sirven de cobertura.
- Las zonas A/B, las salidas y los bordes quedan planos. Funcionan los 4 modos (incluido Bomba). Suelo natural sin losas (`texNatural`).
- Los mapas viejos no cambian (`TERRAIN = null`).
