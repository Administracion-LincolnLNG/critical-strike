# Actualización 14-12-2026 · Interfaz simple y skins mejoradas

Respaldo previo: `index.respaldo-2026-12-14-pre-simple.html`. Capturas: `capturas/v1214/`.

## Interfaz simple (activa por defecto)
- Paneles sólidos (sin vidrio borroso), botones planos, un solo acento rojo, menos brillos y animaciones.
- Fuera los adornos: esquinas rojas de la pantalla, líneas de escaneo y teletipo.
- Barra superior más corta: Mercado, Clanes y Torneos pasan al menú **MÁS ▾**; Ajustes es el engranaje ⚙.
- No se quitó ninguna sección. En **AJUSTES › Interfaz** se puede volver a la **Detallada** (se guarda en `ts_ui`).

## Skins
- La skin ahora cubre culata, guardamanos y tapas (antes solo el cajón). Empuñadura y mira quedan en tono oscuro a juego.
- Texturas con 1,5× más resolución.
- Camuflaje y digital rehechos: manchas orgánicas y pixelado agrupado en 3 tonos, sin costuras.
- Capa de acabado común (variación de pintura, grano fino, vetas de pulido) para todas las skins, incluidas las creadas por el dueño.

## Modelos 3D propios
- Formato recomendado: `.glb` (Blender › Exportar › glTF 2.0 binario), cañón hacia +X, empuñadura en el origen, en metros, menos de ~20.000 triángulos por arma y texturas de 1024 px o menos.

## Pulido HTML5 (tarde)
- Metadatos: descripción, color del tema, vista previa al compartir el enlace (Open Graph y X/Twitter con imágenes de `marca/`), icono para iPhone, modo aplicación en móvil.
- Aviso claro si el navegador no tiene JavaScript, WebGL o no pudo descargar el motor 3D (con botón Recargar).
- Accesibilidad: foco visible con teclado, nombres en botones de solo icono, pestaña activa marcada, Esc cierra el menú MÁS, respeta "reducir movimiento" del sistema.
- Para que la vista previa funcione, sube también la carpeta `marca/` al repositorio.

## Sección DUEÑO (interfaz simple)
- Funciona igual; solo se quitaron los duplicados: las 3 cifras de la cabecera (ya están en Resumen) y los botones de acceso rápido (ya están en el menú lateral).
- La pestaña ♛ DUEÑO ahora sigue el estilo del resto del menú. En la interfaz Detallada se ve como antes.

## Cajas doradas, banners y marcos ornamentados (noche)
Respaldo previo: `index.respaldo-2026-12-14-pre-oro.html`.
- **Caja Corona Dorada** (Premium, 6.500): 12 objetos. Marcos y filigrana de oro sobre laca carmesí, laca negra, mármol, fibra de carbono y Escama Imperial. Especiales: Mariposa, Bayoneta y guantes tácticos.
- **Caja Oro Quebrado** (Premium, 4.800): 12 objetos. Porcelana, cerámica, mármol rojo y obsidiana unidas con vetas de oro, y escamas de dragón con borde dorado. Especiales: Garra, Cazador y guantes de motorista.
- Las skins doradas tienen 3× resolución, barniz grueso y acentos de oro en el arma; las MÍTICAS y ESPECIALES llevan cañón y piezas metálicas de oro pulido.
- Estampados nuevos reutilizables (campo `pat`): `goldframe`, `goldfil`, `kintsugi`, `goldscale`; fondos (`base`): `lacquer`, `marble`, `carbon`, `leather`, `brushed`.
- 4 banners animados: Corona Dorada (Mítica), Estandarte Imperial y Oro Quebrado (Legendarias), Joyero Real (Épica). Marco de oro con volutas, gemas que brillan, destello que recorre el banner.
- 4 marcos animados: Corona Real y Alas Doradas (Míticas), Laurel Imperial (Legendaria), Anillo Quebrado (Épica).
