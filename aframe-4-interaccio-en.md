Previous step: [<<<Animation](aframe-3-animacio-en)

<h1>Interact with objects:</h1>

In this step, we will interact with the cube created in previous steps. You can find the complete code in the repository: https://gitlab.com/webxr/tutorial_a-frame_basic/blob/master/5_cursor.html

The interaction we will implement consists of placing a pointer in front of the camera viewpoint so that as we explore the scene, we hover over different objects. If we hover over an object, we trigger a mouseEnter event, allowing us to start an action, such as an animation, if the object is configured to listen for it.

We start by adding an `<a-camera>` tag to the scene, inside which we display a pointer using the `<a-cursor>` tag. As shown in the example, we define the cursor color in hexadecimal notation so that it contrasts well with the environment colors and remains clearly visible.

```html
      <a-camera>
        <a-cursor color="#66ffff"></a-cursor>
      </a-camera>
```

Next, we add a new animation to our cube (remember it already has a repeating scale animation) with the property `startEvents: mouseenter`, so that it triggers when it detects our cursor. This animation acts on the rotation property and spins the cube:

```html
      <a-box position="3 3 -10" rotation="0 45 45" scale="2 2 2" src="#boxTexture"
             animation__scale="property: scale; dir: alternate; dur: 1000; loop: true; to: 2.2 2.2 2.2"
             animation__mouseenter="property: rotation; startEvents: mouseenter; dur: 300; to: 360 45 45">
      </a-box>
```
The complete scene code looks like this:

```html
    <a-scene environment="preset: yavapai">
      <a-assets>
        <img id="boxTexture" src="oxid.png">
      </a-assets>     
      <a-box position="3 3 -10" rotation="0 45 45" scale="2 2 2" src="#boxTexture"
             animation__scale="property: scale; dir: alternate; dur: 1000; loop: true; to: 2.2 2.2 2.2"
             animation__mouseenter="property: rotation; startEvents: mouseenter; dur: 300; to: 360 45 45">
      </a-box>
      <a-text value="Welcome!" color="#ff0000" position="-0.9 0.2 -3" scale="1.5 1.5 1.5"></a-text>    
      <a-camera>
        <a-cursor color="#66ffff"></a-cursor>
      </a-camera>
    </a-scene>
```

**Next step:** [Import objects>>>](aframe-5-entitats-en)