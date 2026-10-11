Previous step: [<<<Import objects](aframe-5-entitats-en)

<h1>Links:</h1>

In this step, we will add a link to a scene contained in another .html file. You can find the complete code in the repository: https://github.com/hannibalov/mindar/blob/main/aframe/7_link.html

To enable navigation between scenes, A-Frame provides the `<a-link>` tag, which acts as a portal through which we can jump to another HTML file.

`<a-link href="monkey03.html" title="go to monkey" image="#boxTexture2" peekMode="false" position="-2 2 -3"></a-link>`

This tag allows you to define the target HTML file's URL, the image to display, and its position, among other properties. To use an image, add a new `<img>` tag to the `<a-assets>` section. In this example, we use the texture [oxid.png](https://github.com/hannibalov/mindar/blob/main/assets/oxid.png) for the box and the image [toMonkey.png](https://github.com/hannibalov/mindar/blob/main/assets/toMonkey.png) for the portal preview.

The scene code looks like this:

```html
   <a-scene environment="preset: yavapai">
      <a-assets>
        <img id="boxTexture" src="oxid.png">
        <img id="boxTexture2" src="toMonkey.png">
      </a-assets>    
      <a-box position="3 3 -10" rotation="0 45 45" scale="2 2 2" src="#boxTexture"
             animation__scale="property: scale; dir: alternate; dur: 1000; loop: true; to: 2.2 2.2 2.2"
             animation__mouseenter="property: rotation; startEvents: mouseenter; dur: 300; to: 360 45 45">
      </a-box>
      <a-link href="monkey03.html" title="go to monkey" image="#boxTexture2" peekMode="false" position="-2 2 -3"></a-link>    
      <a-camera>
        <a-cursor color="#66ffff"></a-cursor>
      </a-camera>
    </a-scene>
```

**Next step:** [Using iframe>>>](aframe-7-iframe-en)