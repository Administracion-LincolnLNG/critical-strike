# Tactical Strike — FPS táctico en el navegador

Juego en un solo archivo (`index.html`, con HTML y Three.js). Funciona en dos modos:

- **Local:** sin configurar nada, los datos se guardan en el navegador.
- **Nube (Firebase):** cuentas, perfiles, skins, mercado, clanes y torneos se guardan online y se comparten entre todos los jugadores.

---

## 1. Publicarlo en la web con GitHub Pages (gratis)

1. En GitHub crea un repositorio (por ejemplo `tactical-strike`) o usa el que ya tienes.
2. Sube a la raíz del repositorio `index.html`, `README.md` y `firestore.rules`.
3. Ve a **Settings › Pages**. En *Build and deployment* elige **Deploy from a branch**, luego la rama `main` y la carpeta `/ (root)`, y pulsa **Save**.
4. En 1 o 2 minutos el juego queda en `https://TU-USUARIO.github.io/tactical-strike/`.

## 2. Guardar en la nube con Firebase (plan gratuito Spark)

1. Entra en <https://console.firebase.google.com> y pulsa **Crear un proyecto**. Ponle un nombre; Google Analytics no hace falta.
2. **Añadir app web:** en la pantalla del proyecto pulsa el icono **`</>`**, ponle un nombre y pulsa *Registrar app*. **Copia el bloque `firebaseConfig`** que aparece. Esos datos no son secretos y se pueden publicar.
3. **Authentication › Comenzar › Método de acceso:** activa **Correo electrónico/contraseña** y también **Anónimo** (este último sirve para el botón "Entrar como invitado").
4. **Authentication › Configuración › Dominios autorizados › Agregar dominio:** escribe `TU-USUARIO.github.io`.
5. **Firestore Database › Crear base de datos:** elige una ubicación cercana (por ejemplo `southamerica-east1` o `us-central1`) y el **modo de producción**.
6. **Firestore › Reglas:** borra lo que haya, pega el contenido de `firestore.rules` y pulsa **Publicar**.
7. Abre el juego publicado y ve a **AJUSTES › Nube**. Pega el bloque `firebaseConfig` y pulsa **Conectar a la nube**. Ese paso se hace una vez por navegador.
   - Para que valga para **todos los jugadores**, pega la configuración en `index.html`, en la línea `const FIREBASE_CONFIG = null;`, así:
     `const FIREBASE_CONFIG = { apiKey: "...", authDomain: "...", projectId: "...", storageBucket: "...", messagingSenderId: "...", appId: "..." };`
8. **Crea tu cuenta primero:** la primera cuenta registrada en la nube será la del **dueño** (administrador).

## Seguridad

- Las contraseñas las gestiona Firebase Authentication. El juego nunca las guarda ni las incluye en el ZIP.
- Cada perfil privado solo lo puede leer y escribir su dueño.
- El dueño no se puede cambiar y solo él puede asignar roles.
- **Límite del prototipo:** los créditos y las estadísticas se calculan en el navegador, así que un jugador con conocimientos podría modificarlos. Antes de un lanzamiento real conviene mover la economía a un servidor (por ejemplo, con Cloud Functions).
