Previous step: [<<<Environment Setup](aframe-0-entorn-en)

<h1>Scene:</h1>

In this first step, we will create a scene, configure a predefined environment, and add some text. You can find the complete code in the repository: https://gitlab.com/webxr/tutorial_a-frame_basic/blob/master/1_environment.html

We start from a typical HTML document structure divided into HEAD and BODY that we can edit with any plain text editor and save as a new file with the .html extension:

```html
  <HTML>
    <HEAD></HEAD>
    <BODY></BODY>
  </HTML>
```

In the HEAD section, we must include a call to the A-FRAME library:

```html
   <HEAD>
     <script src="https://aframe.io/releases/1.8.0/aframe.min.js"></script>
   </HEAD>
```

And, to immediately have a 3D environment and test the visualization, we can also add a line to the HEAD section that loads the predefined environments library:

```html
   <HEAD>
     <script src="https://aframe.io/releases/1.8.0/aframe.min.js"></script>
     <script src="https://unpkg.com/aframe-environment-component@1.5.0/dist/aframe-environment-component.min.js">  </script>
   </HEAD>
```

In the BODY section, we can add a scene like this:

```html
   <BODY>
      <a-scene environment="preset: arches"></a-scene>
   </BODY>
```

Where `environment="preset: arches"` embeds a predefined environment named `arches` into the scene. We can experiment with other environments: default, contact, egypt, checkerboard, forest, goaland, yavapai, goldmine, threetowers, poison, arches, tron, japan, dream, volcano, starry, and osiris. To learn more about 'environment', see: https://github.com/feiss/aframe-environment-component#parameters

Finally, to add a basic element to the scene, such as text displaying 'Welcome!', we can add another line inside the `<a-scene>` tag using the `<a-text>` tag, as shown here:

```html
   <BODY>
      <a-scene environment="preset: arches">
        <a-text value="Welcome!" color="#ff0000" position="-0.9 0.2 -3" scale="1.5 1.5 1.5"></a-text>
      </a-scene>
   </BODY>
```

Where `value` lets us specify the desired text, and where we can see how we use the color parameters (defining red in hexadecimal notation), position, and scale. By changing parameter values, we can learn how they affect the visualization.


**Viewing modes: desktop, mobile, and inspector:**

To check the result, simply save the file and load it in a web browser.
When viewing A-Frame, a goggles icon appears in the bottom right corner. If working on a computer, this icon toggles fullscreen view, which can be exited by pressing the `ESC` key. If working on a mobile device, this icon toggles split-screen mode for stereoscopic viewing designed for an HMD.
Browsers like Firefox or Chrome also provide an Inspector mode similar to inspecting HTML web page code, designed for examining 3D scenes. It is activated by pressing `Ctrl Alt i`.


**Next step:**
[Assets>>>](aframe-2-assets-en)