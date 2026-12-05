![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-ffffff?style=for-the-badge&logo=threeds&logoColor=black)
![WebXR](https://img.shields.io/badge/WebXR-47848F?style=for-the-badge)
![Gaussian Splatting](https://img.shields.io/badge/Gaussian%20Splatting-6F42C1?style=for-the-badge)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

# Gaussian Splatting + VR model-viewer 

A browser based viewer app to explore Gaussian Splattings from LumaLabs and Supersplat or *.ply, and other 3D models online including WebXR / VR options. I tested with and optimised for Meta Quest 3. Build with Java Script using Three.js and the luma-webGL-library and based the luma-webGL-library framework. -> https://github.com/lumalabs/luma-web-examples
________________

![model-viewer Gaussian Splat screenshot](https://dev.betakontext.de/model-viewer/img/Christoph-Medicus_model-viewer_Hochsitz.jpg?cache=1)

________________


app.js delivers options to showcase and explore Gaussian Splattings f.e. LumaSplats loaded from from local or external servers, *.ply besides to other 3D model types as *.obj, *.gltf and *.fbx. 3D files can be replaced inside the /models folder or put into any other folder, as long as you update the file paths inside of app.js and ad another Button/link in index.html.

index.hmtl delivers a little UI to switch between different models and is the base to showcase app.js in the browser.

Models from https://superspl.at/ can be integrated as sublayer iframe. (In this example -> Euro coin example by ddthree: https://superspl.at/scene/72100825)

overlay.html adds another layer, atm only containing some title/reference text.

________________

Online version: https://dev.betakontext.de/model-viewer

To explore models locally download the whole repository and start a local http-server inside the root directory of the project, f.e. on Linux:

	python3 -m http.server 8000

Then open http://localhost:8000/ in your browser.
ctrl+c in the terminal closes the server.
________________

If you want to develop it further feel free to fork, explore and have fun.

The project got realized with AI assistance and published under MIT licence.
CONTACT: Christoph Medicus | dev@betakontext.de
