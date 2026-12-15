🥊 RING 12 · Todo sobre boxeo

Web estática sobre boxeo con estética de ring y cartel de velada: cuerdas rojas, blancas y azules, tipografía de póster y un cronómetro de asaltos que no para de contar.

Qué incluye
Portada con un cronómetro que alterna rounds de 3:00 y descansos de 1:00.
Categorías de peso: tabla completa, de minimosca a pesado, en libras y kilos.
Campeones y cinturones: fichas por división con los títulos WBA, WBC, IBF y WBO, y un filtro para resaltar el cinturón que quieras.
Leyendas: Muhammad Ali, Sugar Ray Robinson, Rocky Marciano, Mike Tyson, Roberto Durán y Manny Pacquiao.
Peleas para la historia: seis combates míticos, cada uno con un botón que abre la búsqueda en YouTube.
Tema oscuro por defecto y tema claro automático según el sistema.
Diseño adaptable a móvil.
Estructura
ring12/
├── index.html      # Contenido y el pequeño script de campeones y cronómetro
├── styles.css      # Estilos, ordenados en 11 secciones numeradas
├── README.md

Cómo usarla
Descomprime el zip.
Abre index.html en tu navegador. No necesita servidor ni instalación.

Las tipografías (Bebas Neue y Oswald) se cargan desde Google Fonts, así que hace falta conexión a internet para verlas. Sin conexión se usan fuentes de respaldo (Impact y Arial).

Actualizar los campeones

Los cinturones cambian muy rápido. Los datos están en el array D del <script> al final de index.html. Cada división tiene este formato:

js
["Superpluma", "130 lb", {WBA: "Nombre", WBC: "Nombre", IBF: "Nombre", WBO: "Nombre"}, "verificar"],
Usa null si el cinturón está vacante o sin confirmar.
El cuarto valor es opcional: el texto que sale junto al peso (por ejemplo "verificar"). Quítalo si ya has comprobado el dato.
Para añadir una división, copia una línea y cámbiala. Para quitarla, borra la línea.

Importante: los campeones incluidos se consultaron el 15 de diciembre de 2026 en listas públicas (ESPN, BoxRec y prensa) que no siempre coincidían entre sí. Solo aparecen las divisiones que se pudieron confirmar, y las más dudosas llevan la marca «verificar». Antes de usarlo en algo serio, contrasta con BoxRec o con la web de cada organización.

Cambiar los colores

En styles.css, sección 1. Variables y temas:

Variable	Para qué sirve
--red	Rojo del ring (cabeceras, botones, cuerda superior)
--blue	Azul de la cuerda inferior
--gold	Dorado de títulos y marcos
--bg, --bg2	Fondo principal y fondo de tarjetas
--tx, --mut	Texto principal y texto atenuado

Para forzar un tema, añade data-theme="dark" o data-theme="light" a la etiqueta <html>.

Enlaces a las peleas

Los botones «▶ Buscar pelea» abren una búsqueda en YouTube (por ejemplo, «Ali vs Foreman Rumble in the Jungle pelea completa»). No son enlaces directos a un vídeo concreto, para que nunca queden rotos. Si prefieres enlazar un vídeo en particular, cambia el href del botón en index.html.

Tecnologías

HTML, CSS y JavaScript sin librerías ni dependencias.
