Previous step: [<<<Scene](aframe-1-escena-en)

<h1>Incorporating resources (assets):</h1>

In this second step, we will create a texture asset and a primitive shape to apply it to. You can find the complete code in the repository: https://github.com/hannibalov/mindar/blob/main/aframe/3_assets.html
In that repository you will also find the sample image file used ([oxid.png](https://github.com/hannibalov/mindar/blob/main/assets/oxid.png)), although you can use any image from your computer by placing it in your project or `assets/` folder.

To incorporate new assets into the scene, such as images to texture objects, we use the `<a-assets>` tag inside the `<a-scene>` tag as follows:

```html
    <a-scene>
      <a-assets>
        <img id="boxTexture" src="oxid.png">
      </a-assets>     
    </a-scene>
```

In this case, the `<a-assets>` tag includes an image resource. We have used the `<img>` tag with the `id` property (to provide a name that we can later use to reference it, just like we would with a CSS style, for example) and the `src` property referencing the URL of the image file we want to use.

Next, we can add an object to the scene, for instance a cube primitive, and reference the image asset from the object using the `src` property. Just like with the text object in step 1, we can also use properties like position, rotation, or scale:

```html
      <a-box position="3 3 -10" rotation="0 45 45" scale="2 2 2" src="#boxTexture"></a-box>
```

The scene code looks like this (in this example the 'arches' environment from step 1 has been updated to 'yavapai', a desert):

```html
    <a-scene environment="preset: yavapai">
      <a-assets>
        <img id="boxTexture" src="oxid.png">
      </a-assets>     
      <a-box position="3 3 -10" rotation="0 45 45" scale="2 2 2" src="#boxTexture"></a-box>
      <a-text value="Welcome!" color="#ff0000" position="-0.9 0.2 -3" scale="1.5 1.5 1.5"></a-text>
    </a-scene>
```


**Next step:** [Animate objects>>>](aframe-3-animacio-en)