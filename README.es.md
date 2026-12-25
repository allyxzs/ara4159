# Guía de Higiene y Baño · ARA 4159

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4159/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4159/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guía de Higiene y Baño logo">

**Guía interactiva de higiene y baño con orientación educativa, mitos y verdades y preguntas frecuentes.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Guía interactiva de higiene y baño con orientación educativa, mitos y verdades y preguntas frecuentes. La demo es sin conexión y determinista: misma entrada, misma salida, siempre.

- Los mitos viajan más rápido que los hechos: confirma cualquier consejo con tu veterinario o una fuente confiable de salud animal antes de probarlo.
- Usa solo productos para la especie de tu mascota y detente si la piel, las orejas o los ojos se irritan; picazón, olor o heridas persistentes necesitan un veterinario, no otro baño.
- El progreso es información, no presión: una semana más lenta es un dato para el plan, nunca una falla de cuidado.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tu mascota o ti se envía a ningún lugar.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:41590> — inglés por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Temas de la guía** = `16.0`
- **Temas leídos** = `8.0`
- **Temas por semana** = `2.0`
- **Semanas de lectura** = `6.0`

Salidas:

- **Temas restantes**: `8.0`
- **Necesario por semana**: `1.33`
- **Proyección de temas leídos**: `16.0`
- **Leído hasta aquí (%)**: `50.0`

```console
$ ./bin/ara4159 demo
Hygiene & Bathing Guide
{"agent": "ara4159", "name": "Hygiene & Bathing Guide", "inputs": [16.0, 8.0, 2.0, 6.0], "result": [8.0, 1.33, 16.0, 50.0]}
$ ./bin/ara4159 calculate 16.0 8.0 2.0 6.0 1
```

![Figura principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4159","port":41590}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (inglés por defecto, PT, ES, preferencia guardada en `localStorage`) va integrada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las pruebas fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Los datos de tu mascota y tuyos nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: no sustituye al veterinario y no da diagnóstico ni tratamiento. Las decisiones de salud son con tu veterinario; en una emergencia, busca atención veterinaria de inmediato. Usa solo productos para la especie de tu mascota y detente si la piel, las orejas o los ojos se irritan; picazón, olor o heridas persistentes necesitan un veterinario, no otro baño.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (cálculo central con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, un diff del gráfico y una compilación limpia.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (41xx · Mascotas, Animales Domésticos y Cuidado Animal).
