# CLAUDE.md · ollin-studio

Ollin Studio es el IDE del ecosistema: la aplicación con la que el usuario programa PLCs, diseña HMIs y configura variadores y servos.

## Alcance de este repositorio

- **Sí:** interfaz (Tauri 2 + React + TypeScript + Tailwind), editores LD/FBD/SFC/ST, editor de tags y de hardware (estaciones y rack), compilador IEC 61131-3 → WASM, integración del simulador, editor de HMI, servidor MCP, CLI.
- **No:** el motor de ejecución (está en `ollin-runtime`; aquí se usa como dependencia para el simulador), la librería del protocolo (`ollin-link`), el firmware (`ollin-plc`).

## Especificaciones que implementa

| Especificación | Papel de este repositorio |
|---|---|
| [0001 Formato de proyecto](https://github.com/alexrdrzn/ollin/blob/main/docs/specs/0001-project-format.md) | Dueño de la implementación: lee y escribe proyectos |
| [0002 Descriptores](https://github.com/alexrdrzn/ollin/blob/main/docs/specs/0002-device-descriptor.md) | Consume descriptores (catálogo, validación, formularios) |
| [0003 ABI](https://github.com/alexrdrzn/ollin/blob/main/docs/specs/0003-runtime-abi.md) | El compilador **genera** módulos WASM según esta ABI |
| [0004 ollin-link](https://github.com/alexrdrzn/ollin-link/blob/main/docs/specs/0004-ollin-link.md) | Cliente |

## Nombres de paquetes (D26)

Los paquetes JavaScript que salgan de este repositorio (componentes de HMI, SDK…) se publican bajo el scope **`@ollinjs`** en npm (`@ollin` no está disponible). Los crates de Rust usan el prefijo `ollin-`.

## Depende de

`ollin-runtime` (simulador) y `ollin-link` (cliente), como dependencias de Rust por git con etiqueta fija.

## Principios de UX (resumen; ver el roadmap en `ollin`)

Primero el teclado (paleta de comandos), mostrar solo lo necesario según el contexto, compilación y errores en vivo, simulación con un clic, valores en vivo sobre los diagramas, proyecto en texto y compatible con Git.

## Ecosistema Ollin

Ollin es una plataforma abierta para programar PLCs: IDE, runtime, simulador, vPLC, HMI y hardware modular. Está repartida en varios repositorios:

| Repositorio | Contenido |
|---|---|
| [`ollin`](https://github.com/alexrdrzn/ollin) | **Fuente de verdad**: visión, roadmap, decisiones, matriz de compatibilidad y especificaciones compartidas |
| [`ollin-studio`](https://github.com/alexrdrzn/ollin-studio) | IDE (Tauri, escritorio y web): editores PLC (LD, FBD, SFC, ST), HMI, variadores y servos; compilador; simulador; MCP |
| [`ollin-link`](https://github.com/alexrdrzn/ollin-link) | Protocolo entre clientes (Studio, HMI, MCP) y dispositivos (PLC, vPLC, simulador): especificación y librería |
| [`ollin-runtime`](https://github.com/alexrdrzn/ollin-runtime) | Motor de ejecución WASM, ciclo de scan, forzado y watchdog; sin hardware. Incluye el vPLC |
| [`ollin-plc`](https://github.com/alexrdrzn/ollin-plc) | Firmware del PLC (ESP32-S3), OllinBus del lado CPU, hardware y descriptores de las CPUs Oubliq |
| [`ollin-module-sdk`](https://github.com/alexrdrzn/ollin-module-sdk) | SDK de módulos de expansión, OllinBus del lado módulo, firmwares de ejemplo, herramienta de conformidad |

## Reglas para trabajar en el ecosistema

1. **`ollin` es la fuente de verdad.** Antes de implementar algo que toque un contrato entre repositorios (formato de proyecto, descriptores, ABI, ollin-link, OllinBus), lee la especificación vigente en [`ollin/docs/specs`](https://github.com/alexrdrzn/ollin/tree/main/docs/specs). Si la sesión no tiene `ollin` conectado y hace falta, conéctalo en modo solo lectura en vez de suponer.
2. **Primero la especificación, después el código.** Si un cambio altera un contrato, primero se actualiza la especificación (en `ollin` o en el repositorio dueño de esa especificación) y se registra la decisión en `ollin/docs/decisions.md`.
3. **No duplicar documentación entre repositorios.** Se enlaza a la especificación; no se copia.
4. **Idioma:** documentación y especificaciones en español; código, identificadores, nombres de crates y mensajes de commit en inglés.
5. **Licencia:** MIT/Apache-2.0. No agregar dependencias GPL o AGPL.
6. **Ramas:** el trabajo va en ramas y se integra a `main` por pull request.
