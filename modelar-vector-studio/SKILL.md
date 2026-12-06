---
name: modelar-vector-studio
description: Crear modelos 3D y diseños de la mesa vectorial (láser, CNC, rótulos) en Vector Studio a partir de una descripción o de imágenes de referencia, con su servidor MCP o su modo guion: escribir las operaciones, ejecutarlas, revisar las vistas y el informe, corregir y exportar 3MF/STL/SVG/DXF.
---

# Modelar en Vector Studio (3D y mesa vectorial)

Vector Studio es un CAD de escritorio (dibujo vectorial 2D, modelado 3D por extrusión, láser y CNC) que puede construir modelos sin abrir la ventana a partir de una lista de operaciones en JSON. Esta skill explica cómo usarlo desde Claude: con su **servidor MCP** (lo más cómodo) o con su **modo guion**.

Necesita **Vector Studio 1.55 o posterior** instalado en el equipo de la persona. Descarga y manual: https://ia.tumanitasia.es/ Las exportaciones (3MF, STL, SVG, DXF…) respetan la licencia del programa: en la versión de prueba cuentan como exportaciones de prueba; el proyecto `.vstudio` y las capturas no.

## Cómo se ejecuta

1. **Servidor MCP (recomendado).** Si en la conversación hay herramientas `vector-studio` (ayuda, nueva_escena, aplicar, ver, informe, deshacer, rehacer, ejecutar_guion, abrir, guardar, exportar, abrir_en_ventana), trabaja con ellas:
   - llama a `ayuda` una vez al empezar: da la lista completa de operaciones de la versión instalada;
   - `aplicar` recibe una lista de operaciones y es atómica: si una falla, no se aplica ninguna y se explica cuál y por qué;
   - `aplicar` con `"ver": true`, o `ver`, devuelve la hoja de vistas (iso, alzado, perfil, planta) y el informe; `ver` con `["2d"]` enseña la mesa vectorial;
   - `guardar` deja un `.vstudio`, `exportar` escribe 3MF/STL/OBJ/SVG/DXF/EPS y `abrir_en_ventana` abre el modelo en Vector Studio para que la persona siga a mano;
   - los archivos con ruta relativa van a `Documentos\Vector Studio\MCP`.
   Si las herramientas no están, la persona puede conectar el servidor: en Claude Desktop, Ajustes › Desarrollador › Editar configuración, y añadir
   `"mcpServers": {"vector-studio": {"command": "C:\\ruta\\a\\VectorStudio.exe", "args": ["--mcp"]}}` con la ruta real de su `VectorStudio.exe`; después, reiniciar Claude Desktop.
2. **Modo guion**, si puedes ejecutar órdenes en el equipo de la persona (por ejemplo, desde Claude Code):
   `"C:\ruta\a\VectorStudio.exe" --guion modelo.json --salida carpeta [--exportar 3mf,stl,svg,dxf] [--tam 640]`
   En PowerShell, pasa la salida por una tubería para que espere al programa: `& $exe --guion modelo.json --salida salida | Out-String`. En la carpeta de salida quedan el `.vstudio`, `<nombre>-vistas.png` (o `<nombre>-2d.png`), una imagen por vista, `informe.txt` / `informe.json` y lo exportado. `VectorStudio.exe --guion --ayuda` lista las operaciones.
3. **Sin poder ejecutar nada:** escribe el guion JSON completo y pide a la persona que lo ejecute con la orden del punto 2 y que te pase `informe.txt` y la hoja de vistas para revisarlos.

## Método

1. **Entender la pieza.** Uso (imprimir, CNC, maqueta), una medida real de referencia y los requisitos (taladros, tornillería, holguras). Si falta la medida clave, pregunta una sola cosa o asume una razonable y dilo.
2. **Con imágenes de referencia:** saca las proporciones respecto a la medida conocida y apunta los supuestos (grosores, radios, lo que no se ve). Dibuja mentalmente la planta y el alzado antes de escribir.
3. **Descomponer** en cuerpos simples: perfiles extruidos, revoluciones, cajas y cilindros, y luego booleanas. Un id claro por pieza (`base`, `pared`, `taladro1`).
4. **Escribir el guion**, ejecutarlo y **revisar**:
   - `informe.txt`: medidas del conjunto y de cada pieza contra lo que querías, «sólido cerrado» en todo lo que se imprime, avisos;
   - la hoja de vistas: proporciones, taladros donde tocan, nada flotando ni atravesado.
5. **Corregir y repetir** (normalmente 2-4 pasadas). Corrige el guion, no la malla.
6. **Entregar:** exporta 3MF (o STL) para 3D, SVG o DXF para la mesa vectorial, con `--exportar` en la última pasada; enseña la hoja de vistas y di dónde están los archivos, las medidas finales y los supuestos.

## Formato (mm, Z arriba, grados)

```json
{"version": 1, "nombre": "Soporte", "exportar": ["3mf"],
 "operaciones": [
  {"op": "perfil", "id": "l", "puntos": [[0,0],[40,0],[40,5],[5,5],[5,35],[0,35]], "alto": 60},
  {"op": "rotar", "ids": ["l"], "rx": 90},
  {"op": "apoyar", "ids": ["l"]},
  {"op": "redondear", "ids": ["l"], "radio": 1.5},
  {"op": "cilindro", "id": "t1", "x": 25, "y": 15, "z": -1, "radio": 2.5, "alto": 7},
  {"op": "copiar", "id": "t2", "ids": ["t1"], "dy": 30},
  {"op": "restar", "base": "l", "quitar": ["t1", "t2"]}
 ]}
```

Campos comunes al crear: `id`, `nombre`, `color` "#rrggbb", `hueco` (resta a lo que toca, estilo Tinkercad).

**Crear**
- `caja` x y z ancho fondo alto: x, y es la esquina menor; con `centrar`, el centro. Admite `pared` `suelo` `abierto` (arriba|abajo|cerrado) para salir vaciada.
- `cilindro` x y z (centro de la base) radio alto [lados].
- `prisma` x y z radio alto lados [rz].
- `perfil` puntos [[x,y]…] alto z [arcos: abombado por tramo, 1 = semicírculo] [pared…].
- `revolucion` puntos [[radio, altura]…] (perfil cerrado, radio ≥ 0) x y z [angulo] [segmentos]: vasos, pomos, botellas, ruedas.
- `esfera` x y z (centro) radio.
- `forma` clave valores x y z, con clave: esfera, elipsoide, cono (rbx rby rtx rty alto lados), toro, helice, espiral, rosca, tornillo, tuerca. Los valores que falten toman los del diálogo.
- `texto` texto x y z alto (de las letras) [fondo = grosor] [centrar] [fuente] [holgura: contorno desplazado en mm, + engorda para moldes, − adelgaza]. Usa `"fuente": "Go Bold"` (va dentro del programa: el mismo resultado en cualquier equipo; además las letras gruesas estampan mejor).
- `copiar` ids [dx dy dz] [id].

**Colocar**
- `mover` ids dx dy dz;
- `rotar` ids rx ry rz: gira alrededor del centro de su caja, así que después suele ir `apoyar`;
- `apoyar` ids [z];
- `escalar` ids sx sy sz;
- `medidas` ids ancho fondo alto;
- `alinear` ids base alinX/alinY/alinZ = min|centro|max|sobre|debajo [sobre];
- `espejo` ids eje y el plano en x, y o z [copia];
- `borrar` ids · `color` ids color · `hueco` ids.

**Repetir**
- `matriz` ids columnas filas capas pasoX pasoY pasoZ;
- `matriz_circular` ids copias x y z [angulo] [eje] [orientar] [avance].

**Combinar**
- `union` ids, `interseccion` ids, `restar` base quitar.
- El resultado conserva el id de la primera pieza (o el `id` que se dé).
- `restar` da error si lo que se quita no toca la base (dice las dos cajas).

**Acabado**
- `redondear` ids radio [segmentos; 1 = chaflán] [suave] [aristas: todas|cantos|uniones] [angulo: sólo las más vivas, 30]: cantos = bordes que sobresalen; uniones = rincones entre piezas (asa con cuerpo, pared con suelo). Con `suave` la franja se rehace con triángulos regulares: sale liso también en revoluciones y uniones.
- `suavizar` ids [pasadas 3] [intensidad 50] [segmentos: niveles de subdivisión] [angulo: conservar aristas, 30; −1 = alisar también los cantos] [uniformizar: lado mm, 0 auto, −1 no]: alisa sin deformar (rehace antes la malla con triángulos regulares).

## Mesa vectorial (Boceto 2D: láser, CNC, rótulos, plantillas)

Formas planas, sin volumen. Se exportan a SVG, DXF (LightBurn, RDWorks, CNC) o EPS, y se pueden extruir después.

- `capa` nombre [color]: crea la capa (o la elige); las formas siguientes nacen en ella. Para láser, una capa por operación: «Corte» (rojo), «Grabado» (azul), «Marcado».
- Crear:
  - `rectangulo` x y ancho fondo [centrar] [radio: esquinas redondeadas];
  - `circulo` x y radio · `elipse` x y radio radio2 [rz] · `poligono` x y radio lados [rz] · `estrella` x y radio [radio2] [lados 5];
  - `polilinea` puntos [arcos] [abierta] · `linea` puntos (abierta);
  - `texto2d` texto x y alto [fuente "Go Bold"] [centrar] [rz].
- Estilo, en la propia forma o con `estilo` ids: `capa`, `trazo` (mm), `colorTrazo`, `relleno` ("#rrggbb" o "no"), `laser` (cortar | marcar | rellenar | capa).
- Modificar:
  - `contorno` ids distancia (+ fuera, − dentro) [conservar] [id]: contorno desplazado (offset): marcos, holguras de encaje, kerf del láser;
  - `esquinas` ids radio: redondea las esquinas;
  - `extruir` ids alto [z] [pared suelo]: de plano a sólido (para pasar un diseño 2D a 3D);
  - `exclusion` ids.
- `union`, `restar`, `interseccion`, `matriz` (columnas, filas, pasoX, pasoY), `matriz_circular` (copias, x, y, orientar), `mover`, `rotar` (rz), `espejo` (eje x|y, [copia]), `escalar`, `copiar` y `borrar` funcionan igual con formas planas.
- Revisa la vista `2d` y el informe (medidas, áreas y capas). Exporta con `"exportar": ["svg", "dxf"]`.

Reglas de la mesa:
- Los taladros y ventanas de una placa: `restar` de la placa (queda una sola región con agujeros) o, para el láser, simplemente en la capa de corte.
- El texto para grabar va en `rellenar`; para cortar letras sueltas conviene `contorno` +0,5–1 mm y unirlas, o usar una fuente gruesa.
- Las piezas que encajan (lengüetas, ranuras): ajusta con `contorno` la holgura o el kerf (0,1–0,2 mm típicos en láser de CO2).

## Reglas que evitan fallos

- Pieza prismática (L, U, escalones, perfiles de aluminio): un solo `perfil` mejor que cajas unidas.
- Orden: cuerpo → `redondear` → restar taladros. Para redondear sólo donde se juntan piezas, `redondear` con `"aristas": "uniones"` después de la unión. Redondear después de restar o de unir cajas con caras coplanarias da mallas feas.
- Taladros pasantes más largos que la pieza (z −1, alto + 2) para no dejar pieles.
- Evita uniones con caras exactamente coplanarias si luego vas a redondear: mejor un perfil, o que una pieza penetre en la otra.
- Holguras de impresión: 0,2-0,3 mm en encajes, +0,2 mm de radio en taladros para tornillo (M3 → radio 1,7).
- Moldes de texto: haz el molde con `holgura` (un solo contorno desplazado), nunca con varias copias desplazadas (caras coplanarias → malla abierta). Corta el molde en la placa sola antes de unirle nada: deja la cara limpia.
- Piezas que encajan o se cierran (bisagras, tapas, sellos): comprueba el encaje en un guion de prueba aparte: copia una mitad, llévala a su posición cerrada (rotar + mover) e `interseccion` con la otra. «Resultado vacío» = no chocan. Quitando el molde, la intersección mide cuánto penetra el relieve.
- Bisagra impresa en una pieza: eje unido a una mitad, nudos alternos con 0,5 mm de holgura radial y 0,5 mm entre nudos; el eje a la altura de las caras de trabajo + la mitad del hueco que se quiera al cerrar.
- Si una pieza sale «en N piezas sueltas» sin ser texto, algo no se toca: revisa posiciones.
- Si una operación falla, el informe da su número, la causa y lo construido hasta ahí: corrige esa línea.

## Límites (dilo con franqueza)

- **Bien:** piezas mecánicas y paramétricas (soportes, cajas, tapas, carcasas, bridas, engranajes por matriz circular, rótulos) y diseños de la mesa vectorial (placas, plantillas, piezas de corte láser y CNC, cajas de ensamblar).
- **Fuera de alcance:** el modo Dibujo artístico (pintura a mano alzada) no tiene operaciones de guion.
- **Mal:** formas orgánicas (personajes, caras, animales, esculturas): por operaciones no salen bien. Propón el relieve desde imagen del propio programa, o generar la malla con otra herramienta e importarla en Vector Studio para retocarla y exportarla.

## Ejemplos

En la carpeta `ejemplos/` de esta skill hay guiones completos que funcionan: placa para láser (`placa-laser.json`), estampador con bisagra impresa en una pieza (`estampador-bisagra.json`), caja con tapa (`ejemplo-caja.json`) y soporte en L (`ejemplo-soporte.json`). Úsalos como punto de partida.
