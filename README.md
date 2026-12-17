# Sistema Modular de Batallas, Mapas `.MAP` y Luchadores

Este repositorio / paquete reúne el sistema modular construido para crear luchadores personalizados, diseñar tableros tácticos en el formato propio **`.MAP`** (organizados como un tablero de ajedrez con vehículos y peligros) y simular enfrentamientos con reglas especiales.

---

## Componentes del sistema

### 1. `fighter-builder` (Creación y organización de luchadores)
Permite diseñar luchadores personalizados con fichas estructuradas (`Nombre`, `Título / Apodo`, `Origen / Estilo`, `Rol de combate / Carpeta`, `Nivel / Escala de poder`, `Habilidades principales`, `Debilidad o condición` y `Frase o actitud`), clasificarlos por carpetas (`A_distancia`, `Apoyo`, `Control`, `Cuerpo_a_cuerpo`, `Invocador`, `Movilidad`, `Tanque`, además de carpetas especiales como `de_mi_hermana` y `de_mi_hermano_gemelo`) y exportarlos en un archivo `.ZIP` (`fighters pack.zip`).

### 2. `map-generator` (Generador de escenarios en formato `.MAP`)
Genera archivos descargables con extensión **`.MAP`** (formato propio del sistema) estructurados como un **tablero de ajedrez** con columnas (`A, B, C, D...`) y filas (`1, 2, 3, 4...`), índice por coordenadas, zonas clave, vehículos y peligros del terreno:
* `[ ]` : Vacío (espacio fuera del mapa, abismo o zona no transitable).
* `[M]` : Muro (pared, bloque sólido o barrera infranqueable).
* `[S]` : Suelo sin nada (terreno libre y despejado).
* `[H]` : Helicóptero.
* `[T]` : Tanque.
* `[J]` : Jeep.
* `[E]` : Camión cargado de explosivos.
* `[C]` : Cobertura.
* `[B]` : Bandera / base.
* `[~]` : Agua / peligro ambiental.

También admite empaquetar todos los mapas `.MAP` creados en un archivo `.ZIP` (por ejemplo, `mapas_pack.zip`) cuando se solicita.

### 3. `battle-crossover` (Árbitro de batallas)
Simula enfrentamientos entre dos o más combatientes respetando su identidad y universo exactos, equipos con nombre (`'equipo 1': ...`) y combatientes **Sin team** (todos contra todos):
* **Uso automático de `.MAP`:** Detecta archivos `.MAP` disponibles y los usa como campo de batalla (eligiendo uno al azar si hay más de uno, usando el indicado si se nombra uno específico, u omitiéndolo si se pide explícitamente no usarlo).
* **Vehículos en combate:** Integra de forma activa los vehículos presentes en el `.MAP` (`[H]`, `[T]`, `[J]`, `[E]`) según el estilo, tamaño y situación de los luchadores.
* **Modificador `[B]`:** Activa el modo **Robar la bandera** (*Capture the Flag*).
* **Modificador `[P]`:** Convierte el combate en un desafío de **10 horas** por mayor cantidad de enemigos eliminados, con **revivir después de 1 minuto** tras caer.

---

## Contenido incluido hasta ahora

* **Catálogo de luchadores (`fighters pack.zip`):** 19 luchadores repartidos en 9 carpetas (incluyendo incorporaciones como Nadia Morales, Talia Soto, Kaelen Riquelme y Bran Valdivia, junto con las creaciones de mi hermana —Roble-Raíz Ancestral— y de mi hermano gemelo —Kael-09 "Navaja" Vance—).
* **Mapas de ejemplo (`.MAP`):**
  * `helipuerto_cruz_de_hierro.MAP`: Pista/base con forma de **T** (`9 × 8`), dos helicópteros (`[H]` en `B2` y `H2`), coberturas (`[C]`) y drenaje (`[~]` en `E6`).
  * `muelle_niebla_sur.MAP`: Muelle portuario con niebla (`9 × 8`), dos Jeeps (`[J]` en `C3` y `G7`), un helicóptero (`[H]` en `G3`), un camión explosivo (`[E]` en `E4`) y canales de agua (`[~]` en `B6` y `H6`).
* **Empaquetado de mapas (`mapas_pack.zip`):** Incluye los archivos `.MAP` generados y su `resumen_mapas.md`.

---

## Ejemplos rápidos de uso

* **Crear un mapa:** *"Genera un mapa en `.MAP` de una fortaleza en forma de T con tanques y un camión explosivo."*
* **Empaquetar mapas:** *"Crea un `.ZIP` con todos los mapas `.MAP` creados."*
* **Batalla en `.MAP`:** *"Haz una batalla entre Kael-09 'Navaja' Vance y Roble-Raíz Ancestral usando `muelle_niebla_sur.MAP`."*
* **Batalla con modo especial:** *"Batalla con condiciones: [B] | 'equipo 1': Kaelen Viento-Rojo, Aurelio Luz-Alba vs 'equipo 2': Morghul Jinete-Bruma, Jax 'Mecha-Corta' Vance."*

---

## Créditos y autoría
* Formato **`.MAP`**, reglas de juego y diseño del sistema creados por el autor del proyecto.
* Personajes e ideas aportados por el autor, su hermana y su hermano gemelo.
