# ⚔️ El Guerrero Dorado: Edición Cumpleaños

Mini-juego arcade de pelea estilo **16 bits (SNES / Neo Geo)**, hecho como regalo de cumpleaños para mi papá. 🎂

Todo está en un solo archivo `index.html` con HTML, CSS y JavaScript puro, sin librerías ni archivos externos. Los gráficos son pixel art dibujado en Canvas, y la música y los efectos de sonido son chiptune sintetizado con la Web Audio API.

> Hecho por **Wilberth** con mucho cariño para el mejor papá del mundo. ❤️

---

## 🎮 Cómo se juega

Papá, el **Guerrero Dorado**, tiene que vencer a las **Sombras del Estrés y del Cansancio** en 3 niveles.

1. En la pantalla de título toca **"¡ENCENDER EL COSMOS Y JUGAR!"**.
2. Muévete de lado a lado para **esquivar** los ataques de las sombras.
3. Ataca para llenar la barra de **COSMOS**. Solo se llena con los golpes que sí le atinan al enemigo.
4. Cuando el Cosmos llegue al **100%**, usa el ataque definitivo **☀️ SOL DE PAPÁ** para ganar el nivel.
5. Si te quedas sin vida sale **Game Over**, y puedes reintentar el mismo nivel.

### Controles

| Acción | Celular | PC |
|---|---|---|
| Moverse a la izquierda | Mantener **◀** | `←` |
| Moverse a la derecha | Mantener **▶** | `→` |
| ⚡ Ráfaga Dorada | Botón amarillo | `1` o `A` |
| 🌸 Lluvia de Pétalos | Botón rosa | `2` o `S` |
| ☀️ Sol de Papá (definitivo) | Botón de abajo (con Cosmos al 100%) | `3` o `Espacio` |

En el celular puedes moverte y atacar al mismo tiempo con dos dedos.

### Niveles

| Nivel | Enemigo | Ataques |
|---|---|---|
| 1 | Sombras del Estrés (morado) | Disparos apuntados y abanicos de 3 |
| 2 | Sombras del Cansancio (azul verdoso) | Ráfagas seguidas y lluvia de bolas |
| Final | Sombras del Estrés y Cansancio (rojo, con corona) | Abanicos de 5, anillos de disparos, lluvia y todo lo anterior |

Al ganar el nivel final aparece una sorpresa. 🎁

---

## 📁 Estructura del proyecto

```
/
├── index.html   ← todo el juego (gráficos, lógica y audio)
└── README.md
```

---

## 💻 Jugarlo en tu computadora

No hace falta instalar nada: solo abre `index.html` con doble clic en tu navegador (Chrome, Edge, Firefox o Safari).

> 🔊 El audio empieza cuando tocas el botón de inicio, porque los navegadores no dejan reproducir sonido sin que el usuario toque algo primero.

---

## 🐙 Subirlo a GitHub

### Opción A: desde la página de GitHub (sin comandos)

1. Entra a [github.com](https://github.com) y crea un repositorio nuevo, por ejemplo `guerrero-dorado`.
2. Dale clic a **"uploading an existing file"**.
3. Arrastra `index.html` y `README.md`.
4. Dale clic a **Commit changes**.

### Opción B: con Git desde la terminal

```bash
git init
git add index.html README.md
git commit -m "Juego de cumpleaños: El Guerrero Dorado"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/guerrero-dorado.git
git push -u origin main
```

Cambia `TU-USUARIO` por tu usuario de GitHub.

---

## 🚀 Publicarlo en Vercel

1. Entra a [vercel.com](https://vercel.com) e inicia sesión con tu cuenta de GitHub.
2. Dale clic a **Add New… → Project**.
3. Elige el repositorio `guerrero-dorado` y dale clic a **Import**.
4. Deja la configuración así:
   - **Framework Preset:** `Other`
   - **Build Command:** déjalo vacío
   - **Output Directory:** déjalo vacío (o `.`)
5. Dale clic a **Deploy**.

En unos segundos Vercel te da un link como `https://guerrero-dorado.vercel.app`. Ese link ya se puede mandar por **WhatsApp** y se juega directo en el celular, en vertical. 📱

Cada vez que subas cambios a GitHub (`git push`), Vercel actualiza la página solo.

### Alternativa: Vercel CLI

```bash
npm i -g vercel
vercel        # vista previa
vercel --prod # publicar en producción
```

---

## 🛠️ Tecnologías

- **HTML5 Canvas**: pixel art a 270×480 px, escalado con `image-rendering: pixelated`
- **JavaScript puro**: lógica, partículas, colisiones y niveles
- **Web Audio API**: melodía chiptune original en Do menor a 155 BPM (onda cuadrada + bajo triangular + batería) y efectos de sonido
- **CSS**: HUD, botones arcade y diseño responsivo para celular y PC

---

## ❤️ Dedicatoria

> *Te quiero mucho papá, eres el mejor papá del mundo, gracias por siempre apoyarme y por ser mi papá.*

**¡Feliz cumpleaños, papá!** 🎉
