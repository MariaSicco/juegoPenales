# ⚽ PENALES 3D — Atajar y Patear

Juego de penales en 3D, en un solo archivo HTML. **No necesita instalar nada ni tener internet:
abrí `index.html` con el navegador (doble click) y listo.**

## Cómo se juega

Elegís tu equipo, la computadora sortea el rival y elegís uno de los dos modos.
**5 pelotas por sesión.**

### 🧤 Modo ATAJAR (cámara del arquero, primera persona)
- Estás parado en la línea, viendo venir al pateador de la CPU.
- Movés el **mouse** para elegir a qué palo vas a volar.
- **Click** o **Espacio** para volar.
- Podés jugarte antes del remate (llegás más lejos pero adivinás a ciegas) o esperar a
  ver la pelota y volar por reflejo (sabés adónde va, pero perdés alcance por el tiempo
  de reacción). Cuanto más tarde volás, menos te estirás.

### ⚽ Modo PATEAR (cámara de transmisión, detrás del pateador)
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
| `Esc` | Volver al menú |

También funciona con **touch** en celular/tablet.

## Qué tiene adentro

- **Motor 3D propio** escrito a mano sobre canvas 2D: proyección en perspectiva, recorte
  contra el plano cercano, ordenamiento por profundidad (painter's algorithm),
  eliminación de caras traseras, iluminación direccional y niebla.
- **Jugadores animados por esqueleto**: torso, cabeza, brazos y piernas articulados con
  articulaciones redondeadas, con animación procedural de carrera, remate y vuelo del arquero.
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
