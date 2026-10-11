Previous step: [<<<Assets](aframe-2-assets-en)

<h1>Animate objects:</h1>

In this step, we will animate the cube created earlier. You can find the complete code in the repository: https://gitlab.com/webxr/tutorial_a-frame_basic/blob/master/4_animation.html

We add the `animation` component inside the `<a-box>` tag, which we already used in the previous step, where we can specify what type of transformation we want to perform (in this case modifying the scale) and define other parameters. Here we are defining an animation that expands the object from its initial scale (we can see in the `<a-box>` tag that it is 2 on each axis) up to a value of 2.2 (`to="2.2 2.2 2.2"`). Once it reaches its maximum, it alternates with an animation returning to the initial value (`direction="alternate"`), with a duration of 1000 milliseconds (`dur="1000"`), repeating infinitely (`loop="true"`):

```html
      <a-box position="3 3 -10" rotation="0 45 45" scale="2 2 2" src="#boxTexture"
             animation="property: scale; dir: alternate; dur: 1000; loop: true; to: 2.2 2.2 2.2">
        </a-box>
```

The complete scene code looks like this:

```html
    <a-scene environment="preset: yavapai">
      <a-assets>
        <img id="boxTexture" src="oxid.png">
      </a-assets>     
      <a-box position="3 3 -10" rotation="0 45 45" scale="2 2 2" src="#boxTexture"
             animation="property: scale; dir: alternate; dur: 1000; loop: true; to: 2.2 2.2 2.2">
        </a-box>
      <a-text value="Welcome!" color="#ff0000" position="-0.9 0.2 -3" scale="1.5 1.5 1.5"></a-text>
    </a-scene>
```


**Next step:** [Interact with objects>>>](aframe-4-interaccio-en)