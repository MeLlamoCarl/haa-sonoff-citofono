# Sonoff + HAA: abre la puerta del citófono desde Apple Home

[English](README.md) · **Español** · [Guía en PDF](Citofono_con_Sonoff_BasicR4_HAA.pdf)

Convierte un **Sonoff Basic R4** con **[HAA](https://github.com/RavenSystem/esp-homekit-devices)** en un contacto seco conectado **en paralelo al botón de apertura** del citófono. La puerta aparece en Apple Home como **cerradura**: la desbloqueas desde donde estés, da un pulso de 1 segundo y se vuelve a bloquear sola.

Sirve para cualquier citófono cuya puerta se abra **cerrando un contacto** (un botón que une dos bornes). El ejemplo probado es un citófono análogo **Fermax 80447** ([detalles](examples/fermax-80447.es.md)).

<p align="center">
  <img src="images/demo-apple-home.gif" width="220" alt="Abriendo desde Apple Home: se abre la reja y la cerradura se vuelve a bloquear a los 3 s">
  <img src="images/installed.jpg" width="220" alt="Instalación terminada">
</p>

## Contenido
1. [Cómo funciona](#cómo-funciona)
2. [Antes de empezar](#antes-de-empezar)
3. [Modificar el Sonoff Basic R4](#1-modificar-el-sonoff-basic-r4)
4. [Encontrar los bornes del botón](#2-encontrar-los-bornes-del-botón)
5. [Configuración HAA](#3-configuración-haa)
6. [Instalación y pruebas](#4-instalación-y-pruebas)
7. [Problemas comunes](#problemas-comunes)

## Cómo funciona

El portón está afuera, pero toda la instalación va **dentro de la casa**, junto al citófono. El Sonoff aprieta el botón de apertura por ti, así que puedes abrir desde cualquier lugar y sin llave.

![Cómo funciona: portón, citófono y Sonoff](images/diagram-es.png)

Detalle de la conexión:

```
Borne A del citófono ──●──[ botón apertura ]──●── Borne B del citófono
                       │                      │
               Input L ●────[ relé Sonoff ]───● Output L

Alimentación del Sonoff: cargador USB 5 V → pads 5V / GND (sin 220 V)
```

El relé une durante 1 segundo los mismos dos puntos que el botón original. El botón sigue funcionando, y quitando dos cables todo vuelve a como estaba.

## Antes de empezar

> [!WARNING]
> - Después de esta modificación el Sonoff **no puede volver a conectarse a 220 V**. Marca la carcasa: *"NO CONECTAR 220V – modificado"*.
> - Solo sirve para citófonos cuya puerta se abre con un **contacto** (botón). Pide permiso a la administración antes de tocar instalaciones comunes.
> - Lo haces bajo tu propio riesgo.

**Necesitas**
- Sonoff Basic R4 (ESP32-C3) ya flasheado con HAA.
- Cautín (para retirar un componente y soldar dos cables).
- Un cable USB viejo y un cargador de celular de 5 V / 1 A.
- Multímetro con **modo diodo** (sirve uno barato como el DT830B).
- Dos cables delgados hasta el citófono.

## 1. Modificar el Sonoff Basic R4

En el Basic R4 (`BASIC R4 V1.0 2023.07.03`) el contacto del relé está entre **Input L** (COM) y **Output L** (NA). Input L además alimenta la fuente a través del puente rectificador **DB1 (ABS8)**. Al retirar DB1, el relé queda como **contacto seco real**; luego se alimenta la placa con 5 V.

| | |
|---|---|
| ![Etiqueta](images/basicr4-label.jpg) | ![Placa](images/basicr4-board-top.jpg) |

1. **Retira DB1** (el puente rectificador ABS8, recuadro rojo). No hay que cortar pistas. Los círculos naranjos son los pads `5V` y `GND` del paso siguiente.

   ![DB1, 5V y GND en la cara inferior de la placa](images/basicr4-db1.jpg)

2. **Alimenta con 5 V**: suelda un cable USB, **rojo → pad `5V`**, **negro → `GND`** del header de programación. El riel de 5 V alimenta la bobina del relé y el regulador de 3,3 V (U4), así que todo funciona igual.

   ![Cables de alimentación USB](images/basicr4-usb-power.jpg)

3. **Verifica con el multímetro**:
   - Input L ↔ Output L: **abierto** en reposo, **continuidad** con el relé activado.
   - Input L y Output L contra GND: **abierto** siempre (aislado).

| Relé apagado | Relé encendido |
|---|---|
| ![Apagado](images/relay-test-off.jpg) | ![Encendido](images/relay-test-on.jpg) |

> No alimentes el Sonoff desde el cableado del citófono. Ahí no hay 3 V ni 5 V DC (normalmente unos 12 V AC del abrepuertas y líneas de audio), el ESP32-C3 tiene picos de ~300 mA que meten ruido en el audio y cargan la fuente común del edificio, y con 3,3 V el relé no se activa.

## 2. Encontrar los bornes del botón

Este es el botón que el Sonoff va a apretar por ti: el **botón de apertura** (el de la llave) del citófono.

| | |
|---|---|
| ![Botón de apertura del Fermax 80447](images/fermax-80447-button.jpg) | ![Botón de apertura, con el auricular descolgado](images/fermax-80447-button-handset-off.jpg) |

Por dentro, este botón une dos de los bornes donde llegan los cables del edificio. Para saber cuáles:

1. Abre el citófono y ubica el **botón de apertura** (el de la llave). No lo confundas con el **interruptor de colgado** del auricular.
2. Pon el multímetro en **modo diodo (▶|)**. Con las puntas juntas debe marcar ~000; separadas, `1`.
3. Mide desde **cada polo del botón** hasta **cada borne** de la bornera.
   - **000–020** → conexión directa ✅
   - **~250–1000** → pasa por algún componente, ignorar
   - **`1`** → abierto
4. Los dos bornes que marcan ~000, uno por cada polo del botón, son los que buscas.

En el Fermax 80447 fueron los bornes **1** y **3** de la bornera CN1, y el botón de apertura es la pestaña metálica de la derecha (P1):

![Fermax 80447: bornera CN1 y botón de apertura P1](images/fermax-80447-open.jpg)

> El modo diodo funciona bien aunque el citófono esté energizado, porque solo interesan las lecturas cobre contra cobre. En algunos multímetros baratos el rango Ω falla (por ejemplo, `-1` con las puntas juntas): usa el modo diodo.

## 3. Configuración HAA

[`config/lock-basicr4.json`](config/lock-basicr4.json):

```json
{"c":{"io":[[[4,6],2],[[5],6,0,2,1,2000],[[9],6]],"c":1,"l":6,"b":[[9,5]]},"a":[{"t":4,"i":3,"s":1,"0":{"r":[[4,1,1]]},"1":{"r":[[4]]},"b":[[9]]}]}
```

| Clave | Significado |
|---|---|
| `"t":4` | [Lock Mechanism](https://github.com/RavenSystem/esp-homekit-devices/wiki/lock-mechanism) (cerradura). Fuera de casa o con el teléfono bloqueado, iOS pide Face ID o el código. |
| `"0":{"r":[[4,1,1]]}` | Al **desbloquear**: relé GPIO 4 con un **pulso de 1 s** (el tercer valor es el tiempo de inching). |
| `"1":{"r":[[4]]}` | Al **bloquear**: relé apagado. |
| `"i":3` | **Re-bloqueo automático a los 3 s**. |
| `"s":1` | Arranca **bloqueada** después de un corte de luz, para que la puerta nunca se abra sola. |
| `"b":[[9]]` | El botón del Sonoff también da el pulso. Se dejó fuera el GPIO 5 para evitar aperturas por ruido. |
| `"b":[[9,5]]` (en `c`) | **Mantener el botón del Sonoff ~8 s** entra al modo setup. |

Pines del Basic R4: relé GPIO 4, LED GPIO 6, botón GPIO 9, entrada extra GPIO 5.

**Cómo cargarlo**
1. Si estaba emparejado como interruptor, primero **elimínalo de Apple Home**.
2. Entra al modo setup (botón ~8 s), abre la página de setup, pega el JSON y **resetea el emparejamiento HomeKit**.
3. Vuelve a añadirlo en Apple Home.

Los cambios que no alteran el tipo de servicio (por ejemplo, ajustar `i`) no requieren re-emparejar.

## 4. Instalación y pruebas

Conecta **Input L → un borne del botón** y **Output L → el otro**. No tiene polaridad. Mete los cables nuevos en los mismos tornillos junto a los existentes, sin quitar nada.

![Fermax 80447: cables del Sonoff en los bornes 1 y 3](images/fermax-80447-wired.jpg)

Pruébalo en el lugar antes de cerrar todo: el Sonoff cuelga de su cable USB, ya conectado al citófono, y desbloqueas desde Apple Home. Después lo metes en una caja de la pared.

| Prueba en el lugar | Dentro de la caja de la pared |
|---|---|
| ![Prueba en el lugar](images/on-site-test.jpg) | ![Sonoff en la caja](images/sonoff-in-wall-box.jpg) |

**Pruebas de aceptación**
1. El botón original del citófono sigue abriendo.
2. Al desbloquear desde Casa: pulso de ~1 s, se abre la puerta y la app vuelve sola a *Bloqueada* a los ~3 s.
3. Desde fuera de casa con datos móviles: pide Face ID o el código y abre.
4. Al desenchufar y volver a enchufar el cargador, la puerta **no** se abre.

## Citófonos probados

| Citófono | Bornes del botón | Notas |
|---|---|---|
| Fermax 80447 (análogo 4+N, placa 924191-26501) | CN1 **1** y **3** | [detalles](examples/fermax-80447.es.md) |

¿Lo probaste en otro modelo? Abre un issue o PR con los bornes y una foto.

## Problemas comunes

- **El relé da el pulso pero la app queda en *Desbloqueada*.** En Lock Mechanism el re-bloqueo es `"i"`, no `"d"`.
- **Cambié de interruptor a cerradura y no funciona.** Elimina el accesorio de Apple Home, carga el JSON con reset del emparejamiento HomeKit y vuelve a añadirlo.
- **No se puede entrar al hotspot de setup** (Mac, iPad, Android). Con el dispositivo en modo setup, entra desde la red local a **`http://IP_DEL_SONOFF:4567`**. La IP se ve en el router o con una app como Fing.
- **Entrar al modo setup.** Activar 8 veces desde Casa no es práctico con una cerradura de pulso; mantén el botón del Sonoff ~8 s.
- **El multímetro marca `-1` en Ω.** Usa el modo diodo (paso 2).

## Créditos

- [HAA de RavenSystem](https://github.com/RavenSystem/esp-homekit-devices).

## Licencia

[MIT](LICENSE). Los equipos de 220 V y las instalaciones comunes pueden ser peligrosos: hazlo bajo tu propio riesgo.
