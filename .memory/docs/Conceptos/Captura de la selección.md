---
type: concepto
description: Cómo get_selection obtiene el texto seleccionado sin dejar el portapapeles alterado.
aliases: [seleccion, portapapeles]
updated: 2026-12-18
---

## Resumen
Windows no ofrece una API común para leer la selección de otra app, así que se simula Ctrl+C y se lee el portapapeles. El contenido previo se restaura.

## Pasos
1. Guardar el portapapeles actual y vaciarlo.
2. Esperar hasta 2 s a que se suelten Alt, Ctrl, Shift y S, para que no se mezclen con la copia.
3. Marcar una ventana de 1,5 s en la que el `SIGINT` se ignora, porque el Ctrl+C llega también a la consola.
4. Enviar Ctrl+C y comprobar el portapapeles hasta 20 veces (1 s).
5. Restaurar el portapapeles anterior.

## Límites
Si la app enfocada no acepta el Ctrl+C simulado, la selección llega vacía: ver [[backlogs/Selección vacía al pulsar Alt+S]].

## Relacionado
[[docs/Entidades/keyboard]], [[docs/Entidades/pyperclip]], [[docs/Arquitectura]]

## Fuentes
`leer_seleccion.py` (`get_selection`)
