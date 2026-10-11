Previous step: [<<<Links](aframe-6-link-en)

<h1>Using iframe:</h1>

In this step, we show an example of how to embed an external A-Frame scene into a conventional HTML web page using the `<iframe>` tag. You can find the code in the repository: https://gitlab.com/webxr/tutorial_a-frame_basic/blob/master/8_iframe.html

This explanation assumes the reader is familiar with CSS, HTML, and JavaScript.

Embedding an external A-Frame scene using the `<iframe>` tag is straightforward:

`<iframe id="vr1" src="2_box.html"></iframe>`

In the following code, we added some CSS styles and basic HTML structure to size and center the scene, as well as to include a heading and footer text.

Additionally, since the A-Frame scene shows the goggles icon and we do not want fullscreen mode or stereoscopic view to load inside the iframe, we superimposed a `<div>` like this:

`<div id="go" onClick="javascript:document.location='2_box.html'"></div>`

We styled `#go` so that the `<div>` becomes a small semi-transparent rectangle over the icon, so clicking it directly opens the HTML file containing the scene in the browser window.

```html
<!DOCTYPE html>
<html>
  <head>
    <title>A-Frame iframe</title>
    <meta name="description" content="A-Frame iframe example">
	<style>
		#pagina{
			width: 900px;
			margin: auto;
		}
		#header{
			height: 40px;
			text-align:center;
		}

		#VRarea{
			position: relative;
			height: 450px;
			background-color:black;
		}
		#vr1{
			/*width: 900px;
			height: 450px;*/
			width: 100%;
			height: 100%;
		}
		#go{
			position: absolute;
			left: 829px;
			top: 395px;
			width: 53px;
			height: 39px;
			background-color:rgba(0,0,0,0.2);
		}
		p{
			text-align:center;
		}
	</style>
  </head>
  <body>
	<div id="pagina">
		<div id="header">
			<h1>VR A-FRAME</h1>
		</div>
		<div id="VRarea">
			<iframe id="vr1" src="2_box.html"></iframe>
			<div id="go" onClick="javascript:document.location='2_box.html'"></div>
		</div>
		<div id="footer">
			<p>Click on the goggles to enter</p>
		</div>		
	</div>
  </body>
</html>
```
**Next step:** [Publishing the project>>>](aframe-8-publicacio-en)