Previous step: [<<<Home A-Frame](aframe-Home-en)

<h1>Environment Setup:</h1>

Before starting to build scenes in A-Frame, we need a couple of basic web development tools. Both are completely free, standard, and easy to use.

## 1. Code Editor (Visual Studio Code)

To write HTML and JavaScript code, a modern code editor that provides syntax highlighting and error detection is highly recommended.

We recommend **Visual Studio Code (VS Code)**:
- **Download here:** [Visual Studio Code](https://code.visualstudio.com/)
- Installation is standard for your operating system.

## 2. A Local Server (Live Server)

**This is very important:** If you try to open your `.html` file by double-clicking it from your file explorer (using the `file://` protocol), modern web browsers will block the loading of external 3D models (`.gltf`, `.obj`), textures, and images due to security restrictions (CORS policy). It will also prevent testing immersive Virtual Reality / WebXR mode properly.

To allow the browser to load all these resources, we need to serve our project from a local web server. In VS Code, the easiest way is to use the **Live Server** extension.

### How to install Live Server:
1. Open Visual Studio Code.
2. In the left sidebar, click the **Extensions** icon (four puzzle blocks).
3. In the search box, type: `Live Server`.
4. Select the extension created by *Ritwick Dey* and click **Install**.

*💡 How to use it?* When your HTML file is open in VS Code, right-click inside the editor and select **"Open with Live Server"** (or click the *"Go Live"* button on the bottom status bar). Your browser will automatically open and reload the page in real-time whenever you save changes.

## 3. Recommended folder structure

To keep your A-Frame projects organized, we suggest maintaining a clean folder layout:

- `index.html` (your main file containing the A-Frame scene)
- `assets/` (subfolder where you will store textures, images, and 3D models)

You can find all assets and 3D models used throughout this tutorial ready to download in the [assets/ folder of the repository](https://github.com/hannibalov/mindar/tree/main/assets), as well as complete working examples in the [aframe/ folder](https://github.com/hannibalov/mindar/tree/main/aframe).

---

**Next step:** [Scene>>>](aframe-1-escena-en)
