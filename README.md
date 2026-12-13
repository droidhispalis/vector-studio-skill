# Vector Studio · skill para Claude

Skill para que **Claude** diseñe con **Vector Studio**: piezas 3D para imprimir (3MF, STL) y diseños de la mesa vectorial para láser y CNC (SVG, DXF) y el fresado CNC con su G-code, a partir de una descripción o de imágenes de referencia.

Claude escribe las operaciones (cajas, perfiles, revoluciones, booleanas, redondeos, capas de corte y grabado…), las ejecuta en Vector Studio, mira las vistas y el informe de medidas, corrige y exporta.

- Web, descarga y manual: https://ia.tumanitasia.es/
- Necesita **Vector Studio 1.57 o posterior** instalado (Windows) para todas las operaciones (barrido, solevado, vaciado, caras y aristas elegidas, esqueleto, imágenes); con la 1.55 funciona lo básico. El fresado CNC (operaciones `fresadora` y `fresar`, herramienta `fresado`, exportación `gcode`) necesita la 1.62. Las exportaciones respetan la licencia del programa.

## Instalación

### 1. Conectar Vector Studio a Claude Desktop (servidor MCP)

En Claude Desktop: **Ajustes › Desarrollador › Editar configuración** y añade (con la ruta real de `VectorStudio-MCP.exe`, que va junto a `VectorStudio.exe`, con las barras dobladas):

```json
{
  "mcpServers": {
    "vector-studio": {
      "command": "C:\\Programas\\VectorStudio\\VectorStudio-MCP.exe"
    }
  }
}
```

Con Vector Studio 1.55 o 1.56, usa `"command": "...\\VectorStudio.exe"` y `"args": ["--mcp"]`.

Si el archivo ya tiene otros servidores, añade sólo la entrada `"vector-studio"` dentro de `"mcpServers"`. Cierra Claude Desktop del todo y vuelve a abrirlo.

### 2. Añadir la skill

1. Descarga `modelar-vector-studio.zip` (en la web, sección «Con IA», o en las *Releases* de este repositorio), o comprime tú la carpeta `modelar-vector-studio`: el ZIP debe contener la carpeta, no sólo el `SKILL.md`.
2. En Claude: **Personalizar › Skills › + › Crear skill › Subir una skill** y elige el ZIP.
3. Las skills necesitan que esté activada la ejecución de código y creación de archivos (**Ajustes › Capacidades**).

### 3. Pídele algo

- «Diséñame una caja para un Arduino Uno con tapa y agujero para el USB, para imprimir en PLA.»
- «Haz una placa de 80 × 40 mm para cortar en láser con mi nombre grabado y cuatro taladros de 4 mm.»
- «Con esta foto y sabiendo que mide 60 mm de ancho, modela la pieza para imprimirla.»
- «Una botella de 140 mm con asa y paredes de 2 mm», «un muñeco articulado sencillo», «el logotipo de este PNG en relieve de 3 mm».

## Contenido

- `modelar-vector-studio/SKILL.md`: el método y la referencia de operaciones.
- `modelar-vector-studio/ejemplos/`: guiones completos (placa láser, estampador con bisagra, caja, soporte, botella con asa, muñeco con esqueleto) que también se pueden ejecutar con `VectorStudio.exe --guion ejemplo.json`.

---

# Vector Studio · skill for Claude

A skill so that **Claude** designs with **Vector Studio**: 3D parts to print (3MF, STL) and vector table designs for laser and CNC (SVG, DXF) and CNC milling with its G-code, from a description or reference images. Claude writes the operations, runs them in Vector Studio, checks the views and the size report, corrects and exports.

- Website, download and manual: https://ia.tumanitasia.es/en/
- Requires **Vector Studio 1.57 or later** (Windows) for every operation (sweep, loft, shell, picked faces and edges, skeleton, images); 1.55 covers the basics; CNC milling needs 1.62. Exports respect the program licence.

**Install:** add the `vector-studio` MCP server in Claude Desktop (**Settings › Developer › Edit Config**, the JSON above with the real path of `VectorStudio-MCP.exe`, next to `VectorStudio.exe`, then restart Claude Desktop) and upload `modelar-vector-studio.zip` in Claude (**Customize › Skills › + › Create skill › Upload a skill**; code execution and file creation must be on in **Settings › Capabilities**). The skill instructions are in Spanish, and Claude follows them in any language.
