Ejercicio: los clientes, en vez de enviar su posición actual cada frame, sólo envian un paquete cada vez que su input cambia. El contenido del paquete será `[timestamp, x, y, vx, vy, inputs]`. Los clientes, a la hora de renderizar, simularán la posición actual de los demás clientes.

## Problemas:

1. El clock de los ordenadores, no está sincronizado.

   Calcular el desfase entre el clock del cliente y del servidor, y ajustar los timestamps antes de enviarlos