Pas anterior: [<<<Links](aframe-6-link-ca)

<h1>Ús d'iframe:</h1>

En aquest pas mostrem un exemple de com incorporar una escena externa A-Frame dins d'una pàgina web html convencional mitjançant l'ús del tag `<iframe>`. Podeu trobar el codi al repositori: https://gitlab.com/webXR/Tutorial_A-Frame_basic/blob/master/8_iframe.html

Aquesta explicació dona per fet que qui la llegeix coneix CSS, HTML i JavaScript.

Incorporar una escena externa A-Frame mitjançant el tag `<iframe>` és trivial:

`<iframe id="vr1" src="2_box.html"></iframe>`

En el codi següent hem afegit uns quants estils CSS i una mica d'estructura HTML per dimensionar i centrar l'escena, i també per disposar d'un títol i d'un text de peu d'imatge. 

Addicionalment, atès que l'escena A-Frame mostra la icona de les ulleres i no volem que el mode pantalla sencera o el de visió estereoscòpica es carreguin dins de l'iframe, hem superposat un `<div>` així:

`<div id="go" onClick="javascript:document.location='2_box.html'"></div>`

Hem definit l'estil `#go` de manera que el `<div>` esdevé un petit rectangle semitransparent damunt de la icona, de manera que quan cliquem al damunt carreguem directament a la finestra del navegador l'arxiu html que conté l'escena.

```html
<!DOCTYPE html>
<html>
  <head>
    <title>A-Frame iframe</title>
    <meta name="description" content="exemple iframe amb a-frame">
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
			<p>Cliqueu les ulleres per entrar-hi</p>
		</div>		
	</div>
  </body>
</html>
```
**Fi del tutorial** 
[<<<Tornar a l'índex](https://gitlab.com/webXR/Tutorial_A-Frame_basic/wikis/home)

<hr>