# ⚽ PENALES 3D — Atajar y Patear

Juego de penales en 3D, en un solo archivo HTML. **No necesita instalar nada ni tener internet:
abrí `index.html` con el navegador (doble click) y listo.**

## La portada

Al abrir el juego aparece una portada con la foto del creador y el título
**CREADOR DEL JUEGO**, con el estadio girando de fondo. Se entra con un click, un toque
o cualquier tecla (y a los 9 segundos pasa sola).

Para poner la foto hay tres caminos, en este orden de prioridad:

1. **Embebida**: pegar la imagen como *data URI* en la constante `FOTO_CREADOR` del `index.html`.
   Es la única forma de que viaje con el archivo y se vea en cualquier dispositivo.
2. **Al lado del archivo**: dejar la foto como `creador.jpg` en la misma carpeta que `index.html`.
3. **Desde el propio juego**: el link *«elegir foto del creador»* de la portada, que **sólo
   aparece si todavía no hay foto**. La imagen se achica y se guarda **sólo en ese navegador**
   (no se sube a ningún lado). Con la foto ya puesta el link desaparece; para cambiarla,
   apretar **F** en la portada.

Si no hay ninguna, se muestra una silueta y la portada igual queda prolija.
El nombre debajo del título sale de la constante `NOMBRE_CREADOR` (hoy: **Cruz Gonzalez Sicco**).

## Cómo se juega

Elegís tu equipo, la computadora sortea el rival y elegís uno de los dos modos.
**5 pelotas por sesión.**

### 🧤 Modo ATAJAR (cámara detrás del arco)
- La cámara está apenas por debajo del travesaño, detrás de la red: ves **los dos palos**,
  al arquero de espaldas y la corrida del pateador por dentro del arco.
- **Deslizá** (mouse o dedo) para **parar al arquero donde quieras** sobre la línea. No se
  teletransporta: camina, así que hay que anticipar.
- La franja verde sobre la línea te muestra **hasta dónde llegás** volando desde ahí, y el
  triángulo marca dónde estás parado.
- **Click** o **Espacio** (o un **toque** en celular) para volar. Un manotazo corto sale
  rápido; la palomita entera tarda más, así que pararse bien vale tanto como el reflejo.
- Podés jugarte antes del remate o esperar a ver la pelota. Ojo con la **picadita al medio**:
  castiga al que vuela temprano.
- **C** cambia a la cámara en primera persona del arquero.

### ⚽ Modo PATEAR (cámara de transmisión, detrás del pateador)
- El arquero rival **se mueve y te amaga** sobre la línea antes del remate, y ataja en serio:
  a veces te lee la intención y a veces apuesta a un palo.
- Apuntás con el **mouse**: la mira se dibuja sobre el arco, exactamente donde va a ir la pelota.
- **Mantené click** para cargar la potencia (la barra sube y baja: soltá en el momento justo).
  Más potencia = más velocidad pero más error.
- **A / D** (o **←** / **→**) mientras cargás para pegarle con comba.
- Soltá para patear. El arquero de la CPU a veces te la adivina.

### Controles generales
| Tecla | Acción |
|---|---|
| `Click` / `Espacio` | Volar (atajar) · cargar y patear |
| `A` `D` / `←` `→` | Comba |
| `M` | Silenciar / activar sonido |
| `C` | Cambiar la cámara del arquero |
| `Esc` | Volver al menú |

En celular/tablet: **deslizá** para mover al arquero y **tocá** para volar; en modo patear,
mantené el dedo para cargar la potencia.

### Dificultad
Tres niveles (**Fácil / Normal / Difícil**) que cambian todo lo que importa: el alcance y la
velocidad del vuelo, el radio de atajada, cuánto te lee el arquero rival, y la puntería, la
potencia y la cantidad de amagues del pateador de la CPU.

## Qué tiene adentro

- **Motor 3D propio** escrito a mano sobre canvas 2D: proyección en perspectiva, recorte
  contra el plano cercano, ordenamiento por profundidad (painter's algorithm),
  eliminación de caras traseras, iluminación direccional y niebla.
- **Jugadores animados por esqueleto**: torso, cabeza, brazos y piernas articulados con
  articulaciones redondeadas, con animación procedural de carrera, remate y vuelo del arquero.
- **Amagues de verdad**: el pateador mira un palo antes de rematar (a veces te miente) y puede
  frenar la carrera (paradinha); el arquero baila sobre la línea antes del disparo.
- **Puntería por rayo**: el puntero se convierte en un punto real del plano del arco
  (inversa exacta de la transformación de cámara), así lo que ves apuntado es lo que pasa.
- **Estadio nocturno**: cancha rayada, arco con red, tribunas con hinchada que se mueve,
  torres de iluminación, público, compañeros y árbitro.
- **Sonido generado con Web Audio** (sin archivos): murmullo de la hinchada, silbato,
  golpe a la pelota, red, palo, manotazo del arquero y reacción del público
  (gol / atajada / afuera), todo pasado por una **reverberación de estadio + eco**.
- **Física de la pelota**: gravedad, arrastre, efecto/comba, rebotes en el piso, la red y los palos.

## Estructura

```
index.html   ← el juego completo (motor, física, animación, audio y UI)
```

Sin dependencias, sin build, sin servidor.
