# 1. Preparació de l'Entorn

Abans de començar a escriure codi, necessitem preparar el nostre entorn de treball. Tot i que desenvoluparem amb tecnologies web (HTML i JavaScript), no ens serveix obrir directament l'arxiu HTML fent doble clic al navegador. Necessitem un **servidor web local**.

Per què?
Per raons de seguretat, els navegadors moderns bloquegen l'accés a la càmera i als arxius locals (com models 3D) si la pàgina no s'està executant en un servidor (és a dir, si l'URL comença per `file://` en lloc de `http://` o `https://`).

## Eines necessàries

Només necessitarem dues eines completament gratuïtes:

1. **Un Editor de Codi**: Recomanem [Visual Studio Code (VS Code)](https://code.visualstudio.com/), ja que és gratuït, molt utilitzat i té extensions útils.
2. **Un Servidor Local**: Utilitzarem una extensió de VS Code anomenada "Live Server".

### Pas 1: Instal·lar Visual Studio Code
Si encara no ho tens instal·lat, descarrega'l i instal·la'l des de la seva pàgina oficial.

### Pas 2: Instal·lar l'extensió "Live Server"
1. Obre VS Code.
2. Vés a l'apartat d'Extensions (la icona d'uns quadres al menú lateral esquerre).
3. Busca **"Live Server"** (l'autor normalment és *Ritwick Dey*).
4. Fes clic a **Install** (Instal·lar).

### Pas 3: Crear la carpeta del projecte
1. Crea una carpeta nova al teu ordinador (per exemple, `mindar-tutorial`).
2. Obre aquesta carpeta amb VS Code (`Arxiu > Obrir Carpeta...`).
3. Dins de VS Code, crea un nou arxiu anomenat `index.html`.

## L'estructura base d'A-Frame i MindAR

A-Frame és l'entorn de renderitzat 3D que farà que els nostres models es vegin a la pantalla. MindAR és el cervell de visió per computador que interpretarà què veu la càmera. Ambdós s'integren de manera molt natural.

Obre el teu arxiu `index.html` i copia aquesta estructura bàsica de HTML:

```html
<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>El meu primer projecte MindAR</title>
    
    <!-- 1. Importar A-Frame (El motor 3D) -->
    <script src="https://aframe.io/releases/1.8.0/aframe.min.js"></script>
    
    <!-- 2. Importar MindAR i la seva integració amb A-Frame -->
    <script src="https://cdn.jsdelivr.net/npm/mind-ar@1.2.2/dist/mindar-image-aframe.prod.js"></script>
  </head>
  <body>
    <!-- Aquí anirà la nostra escena 3D i AR -->
  </body>
</html>
```

Ja tens el teu entorn preparat! En el pròxim pas, afegirem els elements per fer el nostre primer rastreig d'imatges.

➡️ **[Següent: 2. Rastreig d'Imatges](2-Rastreo-de-Imagenes-ca)**