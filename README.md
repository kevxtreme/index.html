# AmbientIA · Geo-Match Biofísico de Cuencas

Tu comunidad podría tener un territorio afín —o un espejo de contraste— a miles de kilómetros.  
¿Cómo encontrar esa conexión de forma ágil, explicable y con datos abiertos?

**AmbientIA · Geo-Match Biofísico de Cuencas** propone descubrir afinidades territoriales entre ciudades, subcuencas y regiones de **América Latina y el Caribe** a partir de datos abiertos. Funciona con la lógica ágil de una plataforma de emparejamiento —deslizar tarjetas, descubrir rasgos en común y guardar conexiones—, pero aplicada a territorios sin morbo ni clichés románticos: aquí el *match* busca territorios gemelos o espejos que comparten condiciones físicas (clima, relieve, agua) o que contrastan en presión humana y eventos como **El Niño** para entender cómo se comporta una región.

Este repositorio reúne nuestra solución web *offline-first* (`index.html`), un dataset de ejemplo con escenarios del fenómeno de **El Niño** (`ejemplo_el_nino_latam.csv`) y la documentación del enfoque, las fuentes y los límites de los datos.

---

## Empezá por aquí

1. Abrí `Indexx.html` directamente en tu navegador (no requiere servidor ni instalación de librerías externas).
2. Elegí tu ciudad o subcuenca base y ajustá el radio del buffer geodésico (R) o los pesos biofísicos (w_P, w_T, w_Z, w_Q).
3. Deslizá tarjetas o usá los botones para **conectar**, **pasar**, **deshacer** o ir al **mejor match**, y probá mover el **simulador de escenarios** ($\Delta P, \Delta T, \Delta\text{Urb}$).
4. Probá cargar `ejemplo_el_nino_latam.csv` desde el cargador de CSV para sumar nuevas localidades y evaluar escenarios ligados a **El Niño**.



AmbientIA · Geo-Match Biofísico de Cuencas es una plataforma de compatibilidad territorial que adopta la dinámica ágil de una app de emparejamiento—deslizar tarjetas, descubrir afinidades y guardar conexiones—, pero enfocada en ciudades, cuencas y regiones de América Latina y el Caribe sin caer en el morbo o cliché romántico de una app de citas. Aquí el match consiste en hallar territorios gemelos o espejos que comparten condiciones físicas (clima, relieve, agua) o que actúan como contraste para entender cómo responde una región ante cambios y eventos como El Niño.
El sistema combina varias herramientas en una sola interfaz: un mazo de exploración tipo swipe (con opciones para conectar, pasar, deshacer o ir al mejor match, guardar conexiones, filtrar por alcance geográfico y ordenar por afinidad, distancia o modo aleatorio); un motor de afinidad biofísica ponderada basado en distancias estandarizadas (Z-Score) sobre precipitación, temperatura, elevación y escorrentía, junto con el coeficiente de escorrentía 
que, al igual que ajustar rasgos físicos hipotéticos para ver cómo encajan, permite modificar las variables del entorno y recalcular al instante la escorrentía, el uso de suelo y la compatibilidad frente a tu región de origen o cualquier otra que elijas. Además, el programa incluye un cargador abierto de archivos CSV/TXT para que el usuario suba sus propias localidades y datos adicionales—incluyendo factores o anomalías asociadas al fenómeno de El Niño en países o zonas que lo sufren—y el sistema los integre automáticamente al catálogo, al mazo, al mapa y al simulador para evaluar cómo se comporta cada región.

```bash
git clone <URL-DE-TU-REPOSITORIO>
cd <CARPETA-DEL-REPOSITORIO>
