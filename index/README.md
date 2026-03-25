# Euro-Atlantic defense intelligence relationships

Interactive 3D network map for exploring Euro-Atlantic defense intelligence relationships across national agencies, NATO structures, and EU entities.

## Overview

Browser-based visualization built with `Three.js` and `3d-force-graph`.
It helps users inspect how intelligence organizations connect, where information flows, and which cross-alliance links are more constrained.

## Features

- 3D force-directed graph with drag, rotate, and zoom controls
- Category-based node grouping (`National`, `NATO`, `EU`)
- Visual legend for quick interpretation
- Intro modal with context before entering the graph
- Styled navigation for simplified/full/hierarchy views

## Tech Stack

- HTML, CSS, JavaScript
- [Three.js](https://threejs.org/)
- [3d-force-graph](https://github.com/vasturiano/3d-force-graph)
- [three-spritetext](https://github.com/vasturiano/three-spritetext)

## Project Structure

```text
.
|- index.html
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/nato.git
cd nato
```

### 2. Run locally

Because this app loads remote scripts and works best via a local server, start one of these:

```bash
# Python 3
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Usage

- Drag to rotate the scene
- Scroll to zoom
- Hover nodes to inspect organization labels
- Use top navigation to switch views (if additional routes are implemented)

## Roadmap

- Add dedicated pages for `Full Network` and `Hierarchy`
- Add node-click side panel with metadata
- Add filtering by alliance, country, and function
- Add search for agencies and commands

## Contributing

Contributions are welcome.

1. Fork the repo
2. Create a feature branch
3. Commit your changes
4. Open a pull request

