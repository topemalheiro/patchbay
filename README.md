# Patchbay

A visual dataflow programming language that runs in the browser. You wire typed nodes on a canvas, watch values move along the wires while the program runs, change the graph mid-run without restarting it, and export any graph to readable JavaScript.

## Goals

- Typed nodes, loops, conditionals and subgraphs
- A live view of the value on every wire, plus a wire inspector
- Hot edits to a running graph that keep its state
- Export to readable JavaScript that behaves exactly like the interpreter, checked on a suite of test graphs (sorting, parsing, Conway's Life)

## Stack

TypeScript, Node.js and a web editor (canvas/SVG).

## Status

Early design, no release yet.

## License

MIT
