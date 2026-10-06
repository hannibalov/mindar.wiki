# 1. Environment Setup

Before we start writing code, we need to prepare our working environment. Although we will be developing with web technologies (HTML and JavaScript), opening the HTML file directly by double-clicking it in the browser won't work. We need a **local web server**.

Why?
For security reasons, modern browsers block access to the camera and local files (like 3D models) if the page is not running on a server (i.e., if the URL starts with `file://` instead of `http://` or `https://`).

## Necessary Tools

We will only need two completely free tools:

1. **A Code Editor**: We recommend [Visual Studio Code (VS Code)](https://code.visualstudio.com/), as it is free, widely used, and has useful extensions.
2. **A Local Server**: We will use a VS Code extension called "Live Server".

### Step 1: Install Visual Studio Code
If you haven't installed it yet, download and install it from its official website.

### Step 2: Install the "Live Server" extension
1. Open VS Code.
2. Go to the Extensions section (the squares icon in the left side menu).
3. Search for **"Live Server"** (the author is usually *Ritwick Dey*).
4. Click **Install**.

### Step 3: Create the project folder
1. Create a new folder on your computer (for example, `mindar-tutorial`).
2. Open this folder with VS Code (`File > Open Folder...`).
3. Inside VS Code, create a new file named `index.html`.

## The base structure of A-Frame and MindAR

A-Frame is the 3D rendering engine that will make our models appear on the screen. MindAR is the computer vision brain that will interpret what the camera sees. Both integrate very naturally.

Open your `index.html` file and copy this basic HTML structure:

```html
<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>My first MindAR project</title>
    
    <!-- 1. Import A-Frame (The 3D engine) -->
    <script src="https://aframe.io/releases/1.8.0/aframe.min.js"></script>
    
    <!-- 2. Import MindAR and its A-Frame integration -->
    <script src="https://cdn.jsdelivr.net/npm/mind-ar@1.2.2/dist/mindar-image-aframe.prod.js"></script>
  </head>
  <body>
    <!-- Our 3D and AR scene will go here -->
  </body>
</html>
```

Your environment is now ready! In the next step, we will add the elements to perform our first image tracking.

➡️ **[Next: 2. Image Tracking](2-Rastreo-de-Imagenes-en)**