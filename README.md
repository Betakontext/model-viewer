# Model Viewer

3D browser-based viewer with Gaussian Splatting support and WebXR/VR. Optimised for Meta Quest 3.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-ffffff?style=for-the-badge&logo=threeds&logoColor=black)
![WebXR](https://img.shields.io/badge/WebXR-47848F?style=for-the-badge)
![Gaussian Splatting](https://img.shields.io/badge/Gaussian%20Splatting-6F42C1?style=for-the-badge)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

________________

![model-viewer Gaussian Splat screenshot](https://dev.betakontext.de/model-viewer/img/Christoph-Medicus_model-viewer_Hochsitz.jpg?cache=1)

________________


### Features

- Gaussian Splats (Luma Labs / Supersplat)
- Standard 3D formats: `.ply`, `.obj`, `.gltf`, `.fbx`
- WebXR / VR (tested on Meta Quest 3)
- Supersplat scene embedding via iframe
- Simple model-switching UI / Backround b/w switch /removal

### Quick Start

Clone and serve locally

bash

	git clone <repo-url>
	cd model-viewer
	python3 -m http.server 8000



Open:

	http://localhost:8000/

Online demo:

	https://dev.betakontext.de/model-viewer

### Project structure

	├── app.js          # Core viewer logic
	├── index.html      # UI + model switching
	├── overlay.html    # Title / reference overlay
	└── models/         # Place 3D files here

### Adding a model

Drop your file into /models/
Update the path in app.js
Add a button/link in index.html

### Built With

Three.js based on the luma-web-examples framework

### License

MIT.
________________

If you want to develop it further feel free to fork and pull request. But first explore and have fun.

CONTACT: Christoph Medicus | dev@betakontext.de
