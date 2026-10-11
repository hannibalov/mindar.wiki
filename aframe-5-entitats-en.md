Previous step: [<<<Interaction](aframe-4-interaccio-en)

<h1>Import objects:</h1>

In this step, we will incorporate geometry from an external file. You can find the complete code in the repository: https://github.com/hannibalov/mindar/blob/main/aframe/monkey03.html

We will likely want to add more complex objects to the scene than basic primitives allow—possibly models we created ourselves or obtained from a repository.

We can model using any 3D software as long as we export to a format compatible with A-Frame. In this example, we used geometry created in Blender. In the repository, you will find the file in .blend editing format ([monkey03.blend](https://github.com/hannibalov/mindar/blob/main/assets/monkey03.blend)), as well as the exported .obj format ([monkey03.obj](https://github.com/hannibalov/mindar/blob/main/assets/monkey03.obj)) and the accompanying material data file with the .mtl extension ([monkey03.mtl](https://github.com/hannibalov/mindar/blob/main/assets/monkey03.mtl)). These two files, along with the texture image file ([granit.jpg](https://github.com/hannibalov/mindar/blob/main/assets/granit.jpg)), are what A-Frame will use.

The .obj file contains the geometry description, while the .mtl file contains material definitions, including the reference to the image file used for textures—in our case, a JPG.

The code in the .mtl file looks like this:

```
# Blender MTL File: 'monkey03.blend'
# Material Count: 1

newmtl Material.001
Ns 96.078431
Ka 1.000000 1.000000 1.000000
Kd 0.640000 0.640000 0.640000
Ks 0.000000 0.000000 0.000000
Ke 0.000000 0.000000 0.000000
Ni 1.000000
d 1.000000
illum 1
map_Kd granit.jpg
```

We begin by adding two new resources inside the assets section, each inside an `<a-asset-item>` tag: one for the geometry (OBJ) and another for the material (MTL):

```html
        <a-asset-item id="objecte" src="monkey03.obj"></a-asset-item>
        <a-asset-item id="objecte-mtl" src="monkey03.mtl"></a-asset-item>
```

Next, in the root of the scene, we add an `<a-entity>` tag referencing the assets and an animation (which helps us better visualize the geometry and texture):

```html
      <a-entity obj-model="obj: #objecte; mtl: #objecte-mtl"
	  	material="color: red; opacity: 1.0"
	  	position="-3 2 -5"
	  	rotation="0 0 0"
        animation="property: rotation; dir: alternate; dur: 5000; loop: true; to: 360 360 360">
      </a-entity>
```

The scene code looks like this:

```html
   <a-scene environment="preset: forest">
      <a-assets>
        <img id="boxTexture" src="oxid.png">
        <a-asset-item id="objecte" src="monkey03.obj"></a-asset-item>
        <a-asset-item id="objecte-mtl" src="monkey03.mtl"></a-asset-item>
      </a-assets>     
      <a-box position="3 3 -10" rotation="0 45 45" scale="2 2 2" src="#boxTexture"
             animation__scale="property: scale; dir: alternate; dur: 1000; loop: true; to: 2.2 2.2 2.2"
             animation__mouseenter="property: rotation; startEvents: mouseenter; dur: 300; to: 360 45 45">
      </a-box>
      <a-entity obj-model="obj: #objecte; mtl: #objecte-mtl"
	  	material="color: red; opacity: 1.0"
	  	position="-3 2 -5"
	  	rotation="0 0 0"
        animation="property: rotation; dir: alternate; dur: 5000; loop: true; to: 360 360 360">
      </a-entity>
      <a-text value="Welcome!" color="#ff0000" position="-0.9 0.2 -3" scale="1.5 1.5 1.5"></a-text>      
      <a-camera>
        <a-cursor color="#66ffff"></a-cursor>
      </a-camera>
    </a-scene>
```

**Next step:**
[Links>>>](aframe-6-link-en)