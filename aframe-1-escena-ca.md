**[<<<Retorn a l'índex](https://gitlab.com/webXR/Tutorial_A-Frame_basic/wikis/home)**

<h1>Escena:</h1>

En aquest primer pas ens limitarem a crear una escena, dotar-la d'un entorn predefinit i afegir-li un text. Trobareu el codi sencer al repositori: https://gitlab.com/webXR/Tutorial_A-Frame_basic/blob/master/1_environment.html

Partim d'una estructura típica de document HTML dividida en  HEAD i BODY que podem editar amb qualsevol editor de text pla i que guardarem com un document nou amb extensió .html:

```html
  <HTML>
    <HEAD></HEAD>
    <BODY></BODY>
  </HTML>
```

A la part del HEAD hem d'incloure una crida a la llibreria A-FRAME:

```html
   <HEAD>
     <script src="https://aframe.io/releases/1.8.0/aframe.min.js"></script>
   </HEAD>
```

I, per tal de disposar d'un entorn 3D de forma immediata i poder posar a prova la visualització, també podem afegir a la part del HEAD una línia que carregui la llibreria d'entorns predefinits:

```html
   <HEAD>
     <script src="https://aframe.io/releases/1.8.0/aframe.min.js"></script>
     <script src="https://unpkg.com/aframe-environment-component@1.5.0/dist/aframe-environment-component.min.js">  </script>
   </HEAD>
```

A la part del BODY podem afegir una escena així:

```html
   <BODY>
      <a-scene environment="preset: arches"></a-scene>
   </BODY>
```

On `environment="preset: arches"` incorpora a l'escena un entorn predefinit anomenat `arches`. Podem provar amb altres entorns: default, contact, egypt, checkerboard, forest, goaland, yavapai, goldmine, threetowers, poison, arches, tron, japan, dream, volcano, starry i osiris. Podeu saber més sobre 'environment' a: https://github.com/feiss/aframe-environment-component#parameters

Finalment, per incorporar un element bàsic a l'escena, com per exemple un text amb l'expressió 'Welcome!', podem afegir dins del tag `<a-scene>` una línia més amb el tag `<a-text>`com es veu aquí:

```html
   <BODY>
      <a-scene environment="preset: arches">
        <a-text value="Welcome!" color="#ff0000" position="-0.9 0.2 -3" scale="1.5 1.5 1.5"></a-text>
      </a-scene>
   </BODY>
```

On `value` permet incorporar el text que desitgem i on es pot veure com usem els paràmetres de color (definint el color vermell en codificació hexadecimal), la posició i l'escala. Canviant els valors dels paràmetres podrem aprendre com afecten la visualització.


**Modes de visualització: desktop, mòbil i inspector:**

Per comprovar el resultat només ens cal guardar el document i carregar-lo al navegador web.
Quan visualitzem A-Frame apareix la icona d'unes ulleres a la part inferior dreta. Si estem treballant en un ordinador, aquesta icona ens proporciona visió a pantalla completa, de la que podem sortir prement la tecla `ESC`. Si estem treballant amb un dispositiu mòbil, aquesta icona proporciona el mode de pantalla partida per a visió estereoscòpica destinada a un HMD. 
Els navegadors com Firefox o Chrome també proporcionen un mode Inspector similar al que permet examinar el codi de les pàgines HTML, destinat a examinar les escenes 3D. S'activa prement les tecles `Ctrl+Alt+i`


**Proper pas:**
 [Recursos>>>](aframe-2-assets-ca)