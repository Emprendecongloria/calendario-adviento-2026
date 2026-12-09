# Calendario de Adviento 2026 · Gloria Cárdenas

"15 días para encender lo que ya sabes": del 10 al 24 de diciembre se abre una luz cada día a las 8:00 a.m. (hora Colombia). El 25 hay un saludo especial.

Se publica en https://gloriacardenas.net/adviento mediante el despliegue Git de Hostinger (rama `main`, directorio `adviento`).

## Estructura
- `index.html`: la página completa (estilos, contenido de los 16 días y lógica).
- `media/`: audios (`diaNN.mp3`) y videos (`diaNN.mp4`) de Gloria.

## Dónde se cambia cada cosa
Todo está en el bloque `CONFIG` al inicio del `<script>` de `index.html`:
- `medios`: ruta del audio o video de cada día, por ejemplo `"media/dia10.mp3"`. Si un día está vacío, su reproductor no aparece.
- `formularioGHL`: formulario para recibir el aviso diario por correo.
- `senal48`: enlace del Workshop Señal 48 (día 24).
- `receta`: receta del postre del día 25.
- `moneda`: moneda de la Calculadora de Precios.

## Probar antes de tiempo
- `?vista=todo` (o `#vista-todo`): abre todos los días.
- `?hoy=2026-12-15T09:00`: simula una fecha y hora de Colombia.
