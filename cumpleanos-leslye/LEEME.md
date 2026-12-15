# Cumpleaños de Leslye 🎂

Abre `index.html` en un navegador. Las ilustraciones, interacciones y la tonadita instrumental del inicio están incluidas en un solo archivo y funcionan sin internet.

Incluye regalo animado, pastel con velitas que se apagan y vuelven a encender, carta, tres cajas que sueltan rosas, girasoles y corazones de colores, estrellas con deseos, globos que puedes reventar y confeti. La música es la tonadita instrumental original, sintetizada con Web Audio, con un único botón para activar o pausar.

## Personalizar y enviar

En el pie de página, toca **Personalizar felicitación** para cambiar el nombre, la carta y la firma. **Guardar HTML** descarga una copia personalizada con el regalo cerrado. Puedes enviar ese archivo; la persona debe descargarlo y abrirlo en su navegador. Algunas apps de mensajería no ejecutan HTML en su vista previa.

El enlace de GitHub Pages es [Abrir la sorpresa de Leslye](https://danielsol11.github.io/sistema-Danny/cumpleanos-leslye/). El workflow del repositorio publica automáticamente los cambios de `main`; las actualizaciones se ven al terminar el despliegue.

En la página pública, el creador muestra **Copiar enlace** y **Compartir**. También puedes abrir el creador añadiendo `?crear` a la dirección, igual que en las páginas de flores.

Los nombres y las dedicatorias que se comparten por enlace van en el fragmento `#n=...&m=...&de=...`. Cualquier persona que reciba el enlace puede leerlos. La felicitación no tiene un servidor de almacenamiento propio ni reproductores externos.

Se intenta reproducir la tonadita al entrar. Si el navegador bloquea el audio automático, se vuelve a intentar al primer toque o al pulsar **Activar música**. Durante la reproducción, ese mismo botón muestra **Pausar música**. La pausa manual se respeta; la música se detiene al ocultar la pestaña y se reanuda al volver si no se había pausado manualmente.

Las velitas se apagan tocando el pastel, sin usar el micrófono. Cada regalito permite repetir la lluvia de flores o corazones. Las animaciones respetan la preferencia de movimiento reducido.
