# Mythfall

Arena 3D de duelos 1v1 para Windows x64. Jugá por Internet con un amigo, practicá contra la IA o usá el modo local en pantalla dividida.

## [Descargar Mythfall.exe](https://github.com/iancamudev/Mythfall/releases/latest/download/Mythfall.exe)

Guardá el lanzador y abrilo cada vez que quieras jugar. La primera vez necesita conexión para descargar el juego. En los siguientes inicios busca una versión nueva en GitHub y comprueba su firma antes de instalarla. Si te quedás sin conexión, podés abrir la última copia instalada para jugar en local.

El juego se instala en `%LOCALAPPDATA%\Mythfall`. Tus controles, perfiles de PvP e inventario quedan aparte en `%APPDATA%\Godot\app_userdata\Mythfall`.

## Jugar con un amigo

1. Abran **Mythfall.exe** los dos y elijan **Internet → Jugar**.
2. El anfitrión elige **Crear sala** y después **Copiar invitación**. Pasale la invitación completa a tu amigo por privado.
3. El invitado pulsa **Pegar → Unirme**. Los dos confirman con **Estoy listo**.

El anfitrión mantiene el juego abierto. Crear la sala inicia un [túnel temporal de Cloudflare](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/). Puede tardar cerca de un minuto. Si se corta, creen otra sala. Al salir, el conector se cierra.

## Controles

| Acción | Tecla |
| --- | --- |
| Moverte, correr, agacharte y saltar | WASD, Shift, Ctrl y Espacio |
| Cambiar cámara | V |
| Abrir inventario y elegir casilla | Tab, 1–9 o rueda |
| Atacar | Clic izquierdo |
| Bloquear de frente con la espada | Mantener clic derecho |
| Tensar y disparar el arco | Mantener y soltar clic derecho |
| Pulso de separación | F |
| Calibrar el duelo | F2, F3 y F4 |
| Pausar o volver al juego | Esc |
| Reiniciar o pedir revancha | R |

El bloqueo absorbe 30 puntos acumulados y tarda 8 segundos en recuperarse al agotarse. El anfitrión puede ajustar ambos valores en **F2 → Bloqueo de espada**.

## Descarga manual

En [la última versión](https://github.com/iancamudev/Mythfall/releases/latest) también está `Mythfall-Windows-x64.zip`. Extraé la carpeta Windows completa y ejecutá el juego que está dentro. Si usás esa copia directa, las actualizaciones son manuales. Las licencias de los componentes acompañan al juego.
