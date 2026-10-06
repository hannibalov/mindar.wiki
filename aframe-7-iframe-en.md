Paso anterior: [<<<Links](aframe-6-link#es)

<h1>Uso de iframe:</h1>

En este paso mostramos un ejemplo de cómo incorporar una escena externa A-Frame dentro de una página web html convencional mediante el uso del tag `<iframe>`. Podéis encontrar el código en el repositorio: https://gitlab.com/webxr/tutorial_a-frame_basic/blob/master/8_iframe.html

Esta explicación mujer por hecho que quién la lee conoce CSS, HTML y Javascript.

Incorporar una escena externa A-Frame mediante el tag `<iframe>` es trivial:

`<iframe id="vr1" src="2_box.html"></iframe>`

En el código siguiente hemos añadido unos cuántos estilos CSS y un poco de estructura HTML para dimensionar y centrar la escena, y también para disponer de un título y de un texto de pie de imagen.

Adicionalmente, dado que la escena A-Frame muestra el icono de las gafas y no queremos que el modo pantalla entera o el de visión estereoscòpica se carguen dentro del iframe, hemos superpuesto un `<div>` así:

`<div id="go" onClick="javascript:document.location='2_box.html'"></div>`

Hemos definido el estilo `#go` de forma que el `<div>` se convierte en un pequeño rectángulo semitransparent sobre el icono, así cuando clicamos en él cargamos directamente en la ventana del navegador el archivo html que contiene la escena.

```html
<!DOCTYPE html>
<html>
  <head>
    <title>A-Frame iframe</title>
    <meta name="description" content="ejemplo iframe con a-frame">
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
			<p>Clicar en las gafas para entrar</p>
		</div>		
	</div>
  </body>
</html>
```
**Fin del tutorial** 
[<<<Regresar al índice](https://gitlab.com/webXR/Tutorial_A-Frame_basic/wikis/home#es)