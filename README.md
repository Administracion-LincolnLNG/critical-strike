# TACTICAL STRIKES NB

Shooter táctico competitivo en primera persona. Corre en el navegador (un solo archivo `index.html` con Three.js) y está pensado para llegar a **Steam** y a **web multiplataforma**, con controles táctiles para móvil y tablet.

![Lobby](capturas/interfaz/lobby.png)

> Estado: **prototipo jugable (alfa)**. Todo el arte, modelos, logos y texturas son propios, generados por código o con licencia CC0. No usa material de otros juegos ni marcas de terceros.

---

## Qué tiene ahora

### Juego
- **Modos:** Rondas (5 contra 5 con compra), Duelo libre, Escalada y **Bomba** (atacas las primeras rondas y luego defiendes; tecla X para plantar o desactivar).
- **7 mapas:** Refinería 9, Glaciar, Carmesí, Puerto Ceniza, Ruinas Solares, Estación Cero y Almacén 7.
- **Bots con IA** en tres dificultades.
- **Anuncios de multi-baja** en el centro de la pantalla: Doble, Triple, Cuádruple baja e Imparable, con XP extra.
- **Multijugador en línea:** salas de hasta 10 personas con código o enlace, en tres modos. Ver [MULTIJUGADOR-2026-12-28.md](MULTIJUGADOR-2026-12-28.md).

| HUD en modo Bomba | Doble baja |
|---|---|
| ![HUD](capturas/partida/hud-bomba.png) | ![Doble baja](capturas/partida/doble-baja.png) |

### Armas
- **9 armas de fuego:** P-12 Centinela, Juez .44, VX Corsario, KR-9 Vanguardia, Halcón DMR-2, Martillo M8, Bramido LMG-7, Lanza R1 y Tormenta B50.
- **12 cuchillos:** Táctico K1, Garra, Machete Corto, Daga de Doble Filo, Bayoneta Larga, Mariposa, Navaja Plegable, Gancho de Campo, Cazador, Dagas de Empuje, Estilete y Esqueleto. Tienen cachas con forro de color, tornillos, biseles y acanaladuras.
- **4 tipos de guantes.**
- Modelos low-poly con detalle; en ajustes de gráficos hay una versión ligera para equipos modestos.
- Arsenal con una skin equipada por arma y vista 3D (F para inspeccionar).

![Cuchillos](capturas/cuchillos-modelos.png)

### Skins y cajas
- **113 skins** en 6 rarezas (Común, Rara, Épica, Legendaria, Mítica y Especial ★). El resumen completo, por arma y por caja, está en [SKINS.md](SKINS.md).
- **10 cajas:** Suministro, Naturaleza, Fade, Imperial, Joyas, Guantera, Filos, Obsidiana (999 unidades), **Caja de Torneo** (5000 créditos, solo 500 unidades, skins Pro League exclusivas) y **Caja Mystic** (solo como premio).
- Mercado entre jugadores, transferencias con comisión y skins creadas desde imagen por el dueño.

| Tienda | Skins de la Caja de Torneo |
|---|---|
| ![Tienda](capturas/interfaz/tienda.png) | ![Pro League](capturas/cajas/caja-torneo-skins.png) |

### Competitivo
- **Rangos MMR propios:** 7 rangos con 7 estrellas cada uno, más Élite.
- **Clasificación** con nick, rango, MMR, partidas, victorias, K/D, % a la cabeza y precisión.
- **Premios mensuales automáticos:**
  - Top 1: 50 Cajas Mystic. Top 2: 25. Top 3: 15.
  - Puestos 4 a 10: 90.000 créditos (oro).
  - Puestos 11 a 50: logro «Los mejores 50».
  - Puestos 51 a 100: logro «Top 100» y 10 cajas.
- **Placas animadas del Top 10** con el emblema propio **NB PRO LEAGUE**: oro, plata, bronce y colores propios del 4 al 10.
- **Torneos 1 contra 1** (hasta 16 jugadores, cuadro eliminatorio con pases automáticos) y torneos por equipos.
- **Trofeo PIN**, que solo otorga el creador del juego.
- Retos diarios y semanales, 25+ insignias en forma de medalla, trofeos, clanes, chat global y lista de jugadores en línea.

| Clasificación | Cuadro 1 contra 1 |
|---|---|
| ![Tabla MMR](capturas/clasificacion/tabla-mmr.png) | ![Cuadro](capturas/torneos/cuadro-1v1.png) |

![Placas Top 10](capturas/clasificacion/placas-top10.png)

### Cuentas y nube
- Registro e inicio de sesión con correo (Firebase Auth), modo invitado y recuperación de contraseña.
- Progreso guardado en Firestore. Sin conexión, se guarda en el navegador.
- **Panel del dueño:** regalar o quitar créditos, precios, cajas, skins, armas, retos, modos y mapas, premios mensuales, torneos, clanes y jugadores.

| Acceso | Panel del dueño |
|---|---|
| ![Acceso](capturas/interfaz/acceso.png) | ![Dueño](capturas/interfaz/panel-dueno.png) |

---

## Cómo jugar

### En PC (teclado y ratón)
| Acción | Tecla |
|---|---|
| Moverse | W A S D |
| Saltar | Espacio |
| Agacharse | C |
| Caminar en silencio | Shift |
| Disparar / apuntar | Clic izquierdo / clic derecho |
| Recargar | R |
| Armas y cuchillo | 1, 2, 3 (E = cuchillo, Q = arma anterior) |
| Comprar | B |
| Plantar o desactivar la bomba | X (mantener) |
| Inspeccionar el arma | F |
| Pausa | Esc |

### En móvil y tablet (controles táctiles)
Se activan solos en pantallas táctiles (se pueden forzar o quitar en **Ajustes › Controles táctiles**, con sensibilidad y tamaño de botones). Al pulsar ENTRAR el juego pasa a pantalla completa en horizontal.

| Control | Qué hace |
|---|---|
| Joystick (mitad izquierda, aparece donde tocas) | Moverse; poco recorrido = caminar despacio |
| Arrastrar en la mitad derecha | Apuntar / girar la cámara |
| Botón dorado grande | Disparar (mantener = ráfaga; se puede arrastrar para apuntar a la vez) |
| Botón de disparo pequeño (izquierda) | Disparar con el pulgar izquierdo |
| MIRA | Mira telescópica (en el cuchillo: estocada) |
| ⟳ | Recargar |
| ↑ / ↓ | Saltar / agacharse |
| ⇄ y cuchillo | Cambiar de arma / sacar el cuchillo |
| X | Plantar o desactivar la bomba (mantener) |
| Bolsa, ojo, pausa | Comprar, inspeccionar el arma, pausa |

En móvil el HUD se reorganiza (radar arriba a la izquierda, munición arriba a la derecha, salud abajo al centro) para no tapar los botones.

![Controles táctiles](capturas/partida/controles-tactiles.png)

### Pendiente para móvil
- Compatibilidad con mando (Gamepad API) para PC y Steam Deck.
- Disparo automático opcional al apuntar a un enemigo.
- Ajustar la interfaz de los menús a pantallas muy pequeñas.

---

## Publicar la versión web
1. Subir `index.html` a la raíz del repositorio y activar **GitHub Pages** (rama `main`, carpeta raíz).
2. En Firebase (proyecto `tactical-strike-3d`): activar **Authentication** (correo y anónimo), crear **Firestore** y publicar las reglas de `firestore.rules`. El chat, la lista de jugadores en línea y las salas multijugador las necesitan.
3. Añadir el dominio de GitHub Pages en *Authentication › Settings › Authorized domains*.

Las claves públicas de Firebase van en el código; la seguridad la dan las reglas de Firestore. En el repositorio no hay contraseñas.

---

## Lo que falta para Steam
- **Licencias y marca:** registrar el nombre y el logo **TACTICAL STRIKES NB** y revisar los créditos CC0. No usar logos, nombres ni arte de ligas, marcas o juegos de terceros sin un permiso escrito.
- **Empaquetado de escritorio:** envolver el juego con Electron o Tauri, integrar Steamworks (logros, amigos, nube) y preparar los instaladores para Windows, Linux y Steam Deck.
- **Servidor de partidas:** un servidor dedicado con autoridad sobre los disparos (antitrampas), emparejamiento por MMR y regiones. Hoy las partidas en línea las dirige el navegador del anfitrión.
- **Economía protegida:** mover las compras, cajas y premios a funciones de servidor (Cloud Functions) para que no se puedan manipular.
- **Mando** (Gamepad API) y pruebas de los controles táctiles en móviles reales de gama baja.
- **Contenido y pulido:** sonido y música propios, animaciones de personaje, más mapas, ajustes de accesibilidad y rendimiento en equipos modestos.
- **Ficha de Steam:** cápsulas y capturas, tráiler, clasificación por edades (incluye cajas de botín: revisar la normativa de cada país) y política de privacidad.

---

## Créditos
- Motor 3D: [Three.js](https://threejs.org) (MIT).
- Fuentes: Inter y Oxanium (SIL Open Font License), incluidas en el archivo.
- Texturas fotográficas: [Poly Haven](https://polyhaven.com) (CC0). El resto de texturas, modelos y logos están generados por código o son del autor.
