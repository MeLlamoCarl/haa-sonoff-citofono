# Probado: Fermax 80447

[English](fermax-80447.md) · **Español** · [Volver a la guía](../README.es.md)

- Citófono análogo **Fermax**, sistema 4+N, **REF 80447**, placa **924191-26501**.
- Bornera **CN1**: bornes **1, 2, 3, 4, 6**. **CN2**: 4 hilos de colores hacia el auricular.
- **SW1** (bloque azul) = interruptor de colgado. **No es el botón de apertura.**
- **P1** = botón de apertura (el de la llave). Es mecánico y está expuesto: una **pestaña** metálica y un **palito** que se tocan al presionar.

| Cerrado | Abierto |
|---|---|
| ![Cerrado](../images/fermax-80447-closed.jpg) | ![Abierto](../images/fermax-80447-open.jpg) |

## Mediciones (modo diodo, citófono energizado)

| Borne CN1 | Pestaña de P1 | Palito de P1 |
|---|---|---|
| 1 | abierto | **002 ✅** |
| 2 | 475 | abierto |
| 3 | **002 ✅** | abierto |
| 4 | 267 | abierto |
| 6 | 998 | abierto |

**Resultado: el botón de apertura une los bornes 1 y 3 del CN1.**

## Conexión

- Sonoff **Input L → borne 1 del CN1**, **Output L → borne 3 del CN1** (sin polaridad).
- Los cables nuevos van en los mismos tornillos junto a los existentes.

![Conectado](../images/fermax-80447-wired.jpg)
