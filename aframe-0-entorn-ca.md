Pas anterior: [<<<Home A-Frame](aframe-Home-ca)

<h1>Preparació de l'entorn:</h1>

Abans de començar a escriure escenes a A-Frame, necessitem disposar d'un parell d'eines bàsiques de desenvolupament web. Ambdues són completament gratuïtes, estàndard i molt fàcils d'utilitzar.

## 1. L'Editor de Codi (Visual Studio Code)

Per escriure codi HTML i JavaScript, es recomana utilitzar un editor modern que acoloreixi la sintaxi i faciliti la detecció d'errors.

Recomanem **Visual Studio Code (VS Code)**:
- **Descarrega'l aquí:** [Visual Studio Code](https://code.visualstudio.com/)
- La instal·lació és l'habitual de qualsevol aplicació al teu sistema operatiu.

## 2. Un Servidor Local (Live Server)

**Això és molt important:** Si intentes obrir el teu fitxer `.html` fent doble clic des de l'explorador de fitxers (fent servir el protocol `file://`), els navegadors web moderns bloquejaran per seguretat (política CORS) la càrrega de models 3D (`.gltf`, `.obj`), textures i imatges externes, i no permetran provar adequadament el mode immersiu de Realitat Virtual / WebXR.

Perquè el navegador permeti carregar tots aquests recursos, hem de servir el fitxer des d'un servidor web local. A VS Code, la manera més senzilla és utilitzar l'extensió **Live Server**.

### Com instal·lar Live Server:
1. Obre Visual Studio Code.
2. A la barra lateral esquerra, fes clic a la icona d'**Extensions** (icona de quatre blocs).
3. Escriu al cercador: `Live Server`.
4. Selecciona l'extensió creada per *Ritwick Dey* i fes clic a **Instal·lar**.

*💡 Com s'utilitza?* Quan tinguis el teu fitxer HTML obert a VS Code, fes clic dret sobre l'editor i selecciona **"Open with Live Server"** (o prem el botó *"Go Live"* a la barra inferior). S'obrirà automàticament el teu navegador i recarregarà la pàgina en temps real cada vegada que desis canvis.

## 3. Estructura de carpetes recomanada

Per organitzar adequadament els teus projectes amb A-Frame, és recomanable mantenir una estructura ordenada com aquesta:

- `index.html` (el teu fitxer principal amb l'escena d'A-Frame)
- `assets/` (carpeta on desaràs textures, imatges i models 3D)

Pots trobar tots els recursos i models utilitzats al llarg d'aquest tutorial a punt per descarregar a la carpeta [assets/ del repositori](https://github.com/hannibalov/mindar/tree/main/assets), així com els exemples complets muntats a la carpeta [aframe/](https://github.com/hannibalov/mindar/tree/main/aframe).

---

**Proper pas:** [Escena>>>](aframe-1-escena-ca)
