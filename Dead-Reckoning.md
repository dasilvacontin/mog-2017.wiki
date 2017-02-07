Networked games and simulation tools routinely use dead reckoning to predict where an actor should be right now, using its last known kinematic state (position, velocity, acceleration, orientation, and angular velocity). This is primarily needed because it is impractical to send network updates at the rate that most games run, 60 Hz.

The basic solution starts by projecting into the future using linear physics:

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/14852f7657ad848d32b8d75bb9cbbbbf17783e4b)

This formula is used to move the object until a new update is received over the network. At that point, the problem is that there are now two kinematic states: the currently estimated position and the just received, actual position. Resolving these two states in a believable way can be quite complex. One approach is to create a curve (ex cubic Bézier splines, centripetal Catmull–Rom splines, and Hermite curves)[12] between the two states while still projecting into the future. Another technique is to use projective velocity blending, which is the blending of two projections (last known and current) where the current projection uses a blending between the last known and current velocity over a set time.

[Source](https://en.wikipedia.org/wiki/Dead_reckoning#Dead_reckoning_for_networked_games)

## Ejercicio

Los clientes, en vez de enviar su posición actual cada frame, sólo envian un paquete cada vez que su input cambia. El contenido del paquete será `[timestamp, x, y, vx, vy, inputs]`. Los clientes, a la hora de renderizar, simularán la posición actual de los demás clientes.

### Problemas:

1. El clock de los ordenadores, no está sincronizado.

   Calcular el desfase entre el clock del cliente y del servidor, y ajustar los timestamps antes de enviarlos