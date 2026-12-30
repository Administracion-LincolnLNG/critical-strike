# Multijugador en línea (28-12-2026)

Botón **MULTIJUGADOR** junto a JUGAR. Hasta 10 personas por sala.

## Para activarlo (una sola vez)
1. Sube `index.html` a la raíz del repositorio.
2. En Firebase › Firestore Database › **Reglas**, pega todo `firestore.rules`, cambia `CORREO_DEL_CREADOR` por el correo con el que entras al juego y pulsa **Publicar**. Sin este paso no se pueden crear salas.

## Cómo se juega
- **Crear sala:** eliges modo y mapa. Pública (sale en la lista) o privada (solo con código).
- **Invitar:** código de 6 caracteres o enlace `?sala=CÓDIGO`, que entra solo al iniciar sesión.
- **Partida rápida:** entra en una sala abierta o crea una.
- **Modos:** Rondas por equipos (a 5 rondas, con compra y cambio de lado cada 4), Duelo por equipos (30 bajas u 8 min) y Todos contra todos (20 bajas o 6 min).
- **Tab** muestra el marcador (en móvil, toca el marcador de arriba). Los compañeros llevan su nombre encima y no reciben daño tuyo. Al morir en Rondas observas a un compañero.
- Se puede entrar con la partida empezada; en Rondas se juega desde la siguiente.
- Las partidas dan XP, créditos, retos y **MMR** (desde el 29-12-2026): Rondas por equipos mueve unos 30 puntos y los dos duelos unos 12. El empate no cambia el MMR y abandonar cuenta como derrota. Si el anfitrión cierra la sala a mitad de partida, los demás no ganan ni pierden puntos.

## Cómo funciona
Firebase guarda la sala y pone en contacto a los jugadores; después los navegadores se hablan directamente (WebRTC). El navegador de quien crea la sala es el anfitrión y decide vida, bajas, rondas y marcador.

## Límites
- Si el anfitrión cierra la pestaña, la partida termina para todos.
- En redes muy cerradas (empresa, algunos datos móviles) la conexión directa puede fallar; se arregla con un servidor TURN en `MP_ICE`.
- Al conectar directamente, los navegadores de la sala conocen la dirección IP de los demás.
- Hay comprobaciones de cadencia, daño máximo y fuego amigo, pero un anfitrión tramposo no se puede evitar sin un servidor dedicado.
- El modo Bomba y Escalada siguen siendo solo contra bots.

## Probado
Con navegadores Chrome reales y un Firebase simulado en una misma máquina: 2, 3 y 4 jugadores, los 3 modos, entrada tardía, revancha, abandono, cierre del anfitrión, enlace de invitación y permisos. Sin probar: con internet real entre casas distintas, en móvil real, ni con 10 jugadores.

## Corregido de paso
El cuchillo hacía doble daño de frente en vez de por la espalda; ahora es por la espalda, también contra bots.

Respaldo: `index.respaldo-2026-12-28-pre-multijugador.html`
