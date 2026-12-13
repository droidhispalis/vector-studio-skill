---
name: modelar-vector-studio
description: Crear modelos 3D y diseños de la mesa vectorial (láser, CNC, rótulos) en Vector Studio a partir de una descripción o de imágenes de referencia, con su servidor MCP o su modo guion: escribir las operaciones, ejecutarlas, revisar las vistas y el informe, corregir y exportar 3MF/STL/SVG/DXF.
---

# Modelar en Vector Studio (3D y mesa vectorial)

Vector Studio es un CAD de escritorio (dibujo vectorial 2D, modelado 3D por extrusión, láser y CNC) que puede construir modelos sin abrir la ventana a partir de una lista de operaciones en JSON. Esta skill explica cómo usarlo desde Claude: con su **servidor MCP** (lo más cómodo) o con su **modo guion**.

Necesita **Vector Studio 1.57 o posterior** (1.55 para lo básico) instalado en el equipo de la persona. Descarga y manual: https://ia.tumanitasia.es/ Las exportaciones (3MF, STL, SVG, DXF…) respetan la licencia del programa: en la versión de prueba cuentan como exportaciones de prueba; el proyecto `.vstudio` y las capturas no.

## Cómo se ejecuta

1. **Servidor MCP (recomendado).** Si en la conversación hay herramientas `vector-studio` (ayuda, nueva_escena, aplicar, ver, informe, caras, referencia, arbol, editar_paso, fresado, deshacer, rehacer, ejecutar_guion, abrir, guardar, exportar, abrir_en_ventana), trabaja con ellas:
   - llama a `ayuda` una vez al empezar: da la lista completa de operaciones de la versión instalada;
   - `aplicar` recibe una lista de operaciones y es atómica: si una falla, no se aplica ninguna y se explica cuál y por qué;
   - `aplicar` con `"ver": true`, o `ver`, devuelve la hoja de vistas (iso, alzado, perfil, planta) y el informe; `ver` con `["2d"]` enseña la mesa vectorial;
   - `guardar` deja un `.vstudio`, `exportar` escribe 3MF/STL/OBJ/SVG/DXF/EPS y `abrir_en_ventana` abre el modelo en Vector Studio para que la persona siga a mano;
   - `referencia` fija una imagen (foto, boceto, plano) que sale como primera casilla de cada hoja de vistas, para comparar el modelo con ella;
   - `caras` lista las caras planas de una pieza (normal, centro, área) para apuntar con `en`;
   - los archivos con ruta relativa van a `Documentos\Vector Studio\MCP`.
   Si las herramientas no están, la persona puede conectar el servidor: en Claude Desktop, Ajustes › Desarrollador › Editar configuración, y añadir
   `"mcpServers": {"vector-studio": {"command": "C:\\ruta\\a\\VectorStudio-MCP.exe"}}` con la ruta real de `VectorStudio-MCP.exe` (va junto a `VectorStudio.exe` desde la 1.57; en versiones anteriores, `VectorStudio.exe` con `"args": ["--mcp"]`); después, reiniciar Claude Desktop.
2. **Modo guion**, si puedes ejecutar órdenes en el equipo de la persona (por ejemplo, desde Claude Code):
   `"C:\ruta\a\VectorStudio.exe" --guion modelo.json --salida carpeta [--exportar 3mf,stl,svg,dxf] [--tam 640]`
   En PowerShell, pasa la salida por una tubería para que espere al programa: `& $exe --guion modelo.json --salida salida | Out-String`. En la carpeta de salida quedan el `.vstudio`, `<nombre>-vistas.png` (o `<nombre>-2d.png`), una imagen por vista, `informe.txt` / `informe.json` y lo exportado. `VectorStudio.exe --guion --ayuda` lista las operaciones.
3. **Sin poder ejecutar nada:** escribe el guion JSON completo y pide a la persona que lo ejecute con la orden del punto 2 y que te pase `informe.txt` y la hoja de vistas para revisarlos.

## Método

1. **Entender la pieza.** Uso (imprimir, CNC, maqueta), una medida real de referencia y los requisitos (taladros, tornillería, holguras). Si falta la medida clave, pregunta una sola cosa o asume una razonable y dilo.
2. **Con imágenes de referencia:** saca las proporciones respecto a la medida conocida y apunta los supuestos (grosores, radios, lo que no se ve). Dibuja mentalmente la planta y el alzado antes de escribir. Con el MCP, fija la imagen con `referencia` y compárala con cada hoja de vistas. Si la imagen es una silueta nítida (logotipo, perfil, pieza plana sobre fondo liso), `vectorizar` la traza y con `alto` la extruye; una foto en escala de grises se convierte en relieve con `relieve_imagen`.
3. **Descomponer** en cuerpos simples: perfiles extruidos, revoluciones, barridos, solevados, cajas y cilindros, luego booleanas, y al final el trabajo sobre caras y aristas concretas (extruir, insetar, redondear, vaciar). Un id claro por pieza (`base`, `pared`, `taladro1`). Formas orgánicas: `esqueleto` (huesos con su grosor) y después `suavizar`.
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

**Sólidos avanzados**
- `barrido`: una sección recorre un camino en el espacio. Sección: `puntos` [[x,y]…] (x a lo ancho, y hacia arriba), `radio` [lados] o `ancho` y `alto`. `camino` [[x,y,z]…] (sin z, la de `z`), [cerrado: aro] [suave: curva por los puntos] [escala: % de la sección al final] [giro: grados de torsión]. Tubos, asas, cables, molduras, raíles, aros.
- `solevado` perfiles [{z, radio [lados] | ancho fondo | puntos, x, y, rz}…] (2 o más, z subiendo) [segmentos 64]: jarrones, botellas, transiciones de redondo a cuadrado, cascos de barco por cuadernas.
- `vaciar` ids pared [suelo] [abierto: arriba|abajo|cerrado|cara + `en`]: cáscara de cualquier sólido (también mallas unidas y solevados).
- `cortar` ids eje valor [quedar: menos|mas|ambas (la otra mitad toma `id`)]: partir por un plano (dos mitades para imprimir, quitar lo que sobra).
- `esqueleto` huesos [{de:[x,y,z], a:[x,y,z], r1, r2}…] [celda] [suavidad] [pasadas]: una piel lisa envuelve los huesos y funde las uniones. Figuras, animales, mangos ergonómicos, ramas. Varios huesos pueden salir del mismo punto.
- Muelles, espirales, roscas, tornillos y tuercas: `forma` (helice, espiral, rosca, tornillo, tuerca).

**Caras, aristas y vértices elegidos** (`en`, sobre una sola pieza en `ids`)
- `en`: `{"cara": arriba|abajo|delante|detras|izquierda|derecha|mayor|todas}`, `{"normal": [x,y,z]}`, `{"aristas": un lado (el borde de esa cara)|x|y|z (paralelas a ese eje)|cantos|uniones|todas}`, `{"vertices": un lado|todos}`.
- Se afina con `"zona": [[xmin,ymin,zmin],[xmax,ymax,zmax]]` (el centro del elemento dentro), `"cerca": [x,y,z]` (sólo el más cercano), `"todas": true` (con un lado, todas las que miran hacia allí y no sólo las más exteriores) y `"angulo"` (aristas vivas desde 30°).
- `redondear` ids en radio [segmentos 6] [alcance: solo|tangente|unidas] [suave]: «tangente» sigue la curva (todo el borde de un cilindro con una sola arista); «unidas», todas las aristas vivas conectadas.
- `chaflan` ids distancia [en] (sin `en`, todas las aristas vivas).
- `extruir_cara` ids en distancia (− hunde) [escala: % de la tapa]: resaltes, rebajes, troncos de pirámide, desmoldeo.
- `insetar` ids en distancia: deja elegida la cara interior; la operación de cara siguiente **sin `en`** (`extruir_cara` con distancia − para un rebaje o + para un resalte con marco, `mover_cara`…) actúa sobre ella; `redondear` y `chaflan` sin `en` siguen siendo de toda la pieza.
- `mover_cara` ids en dx dy dz · `escalar_cara` ids en escala (%) · `girar_cara` ids en angulo · `subdividir` ids en columnas filas · `dividir_arista` ids en segmentos.
- Si no sabes qué hay, la herramienta MCP `caras` lista las caras; si una consulta no encuentra nada, el error lo dice: relaja el filtro (`todas`, `tolerancia`) o usa `cerca`.

**Desde una imagen** (ruta png/jpg del equipo donde corre Vector Studio)
- `vectorizar` ruta ancho x y (centro) [alto: extruye y une] [umbral %] [invertir] [desenfoque] [motas mm²] [tolerancia mm] [colores]. Sin `alto` deja formas planas en la mesa vectorial; el `id` nombra a todas para `extruir`, `restar`, `mover`…
- `relieve_imagen` ruta ancho alto (del relieve) x y z [grosor: base, 1] [invertir: lo oscuro alto, litofanías] [segmentos: resolución 300].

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

## Fresadora CNC (Vector Studio 1.62 o posterior)

Para preparar el fresado de lo modelado en una router GRBL (o Mach3, LinuxCNC…):
- `{"op":"fresadora","fresadora":{"grosor":18,"origen":"esquina","zCero":"superficie","cambiar":[{"fresa":5,"paso":8}]}}`: material (`grosor`, `margen`, o `material` [x,y,ancho,fondo]), `zSeguridad`, origen (esquina|centro|dibujo), Z = 0 (superficie|mesa) y tabla de fresas (`fresas` la sustituye: nombre, tipo plana|bola|v, diametro, anguloV, avance, avanceZ, rpm, pasadaZ, paso; `cambiar` toca valores por número). Tabla por omisión: 1 Plana 6 · 2 Plana 3 · 3 V 90° 12 · 4 V 60° 6 · 5 Bola 3 · 6 Bola 1 mm.
- `{"op":"fresar","ids":[…],"cnc":{"operacion":"perfil_fuera|perfil_dentro|linea|cajera|taladro|v|relieve|ninguna","fresa":1,"profundidad":6,"pestanas":3}}`. Un sólido sólo se fresa como `relieve`: ahí `fresa` es la del acabado (una bola), `desbaste` la del desbaste (sin él, la plana más gruesa; −1 = sin desbaste), `repaso` una fresa más fina que sólo pasa donde la del acabado no cabe, `direccion` x|y|xy (xy = pasada cruzada, el mejor acabado) y `sobrematerial` (mm, 0,5 por omisión). Más exactitud: paso lateral más corto en la fresa del acabado (`cambiar` con `paso` 8–10).
- Revisa con la herramienta `fresado` (programas en el orden en que se lanzan, con su fresa, fases y tiempo, avisos y la simulación) y exporta con `exportar` formato `gcode`: un `.nc` por cada cambio de fresa. En guion, `"exportar":["gcode"]`.
- No manejas la máquina: la persona envía los programas desde el compositor CNC de Vector Studio («Enviar a la máquina (GRBL)…»), cambiando la fresa y el cero Z entre uno y otro.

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

## Piezas complejas: receta

1. Cuerpo base con la operación que mejor describe su forma: `perfil` (prismático), `revolucion` (de torno), `barrido` (sigue un camino), `solevado` (cambia de sección), `esqueleto` (orgánico).
2. Trabajo sobre caras: `insetar` + `extruir_cara` para resaltes y rebajes, `extruir_cara` con `escala` para desmoldeos.
3. Booleanas: taladros, alojamientos, uniones con otras piezas.
4. Acabado: `redondear` con `en` en las aristas que toca (con `alcance` tangente para bordes curvos), `chaflan` en los cantos de apoyo, y al final `vaciar` si es una carcasa.
5. Revisa vistas e informe tras cada bloque, no sólo al final.

## Límites (dilo con franqueza)

- **Bien:** piezas mecánicas y paramétricas (soportes, cajas, tapas, carcasas, bridas, engranajes, tubos y asas), formas de torno y de sección variable (jarrones, botellas), siluetas desde imagen y relieves, y diseños de la mesa vectorial (placas, plantillas, piezas de corte láser y CNC).
- **Aceptable:** formas orgánicas sencillas con `esqueleto` (muñecos, animales estilizados, mangos): proporciones y volumen bien, sin detalle fino (caras, dedos, pelo).
- **Fuera de alcance:** el modo Dibujo artístico (pintura a mano alzada) y la escultura a pincel no tienen operaciones de guion.
- **Mal:** esculturas detalladas y personajes realistas. Propón una figura base con `esqueleto` para retocarla a pincel en el programa, el relieve desde imagen, o generar la malla con otra herramienta e importarla en Vector Studio para retocarla y exportarla.

## Ejemplos

En la carpeta `ejemplos/` de esta skill hay guiones completos que funcionan: placa para láser (`placa-laser.json`), estampador con bisagra impresa en una pieza (`estampador-bisagra.json`), caja con tapa (`ejemplo-caja.json`), soporte en L (`ejemplo-soporte.json`), botella con asa por solevado, vaciado y barrido (`botella-con-asa.json`) y muñeco con esqueleto (`muneco-esqueleto.json`). Úsalos como punto de partida.
