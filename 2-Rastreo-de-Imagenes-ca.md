# 2. Rastreig d'Imatges i Selecció del Target

Atès que ja coneixes A-Frame, la part del codi web per al rastreig d'imatges et resultarà molt senzilla. No obstant això, el **major repte** en qualsevol projecte d'Image Tracking no és el codi, sinó **triar la imatge correcta** (el *Target*).

Si la imatge física no és bona, el model 3D tremolarà, desapareixerà ràpidament o ni tan sols arribarà a mostrar-se.

## 2.1 Què fa que una imatge sigui bona per a AR?

MindAR, igual que altres motors de visió per computador, no "veu" la imatge com els humans. En el seu lloc, la passa a escala de grisos i extreu **Punts de Característica (Feature Points)**. Un punt de característica és típicament un canvi brusc de contrast, com una cantonada o una vora afilada.

Basant-nos en la guia oficial de MindAR, aquí tens les 4 regles d'or:

### 1. Alt nombre de cantonades i vores definides
L'algoritme busca "cantonades" (píxels que tenen canvis bruscos d'intensitat en múltiples direccions). 
* ❌ **Malament:** Cercles perfectes, línies rectes simples o logotips minimalistes.
* ✅ **Bé:** Imatges detallades, paisatges urbans, molt de text o il·lustracions complexes.

### 2. Evitar degradats i colors sòlids
Com que MindAR descarta el color i busca contrast, els degradats suaus o els grans fons d'un sol color es consideren àrees "buides" per a l'algoritme.
* ❌ **Malament:** Un cel blau gegant o un degradat suau de vermell a groc.
* ✅ **Bé:** Imatges amb textures rugoses, patrons caòtics o alt contrast en blanc i negre.

### 3. Evitar patrons repetitius
Si la teva imatge té un patró que es repeteix (com un tauler d'escacs o una paret de maons), l'algoritme extraurà molts punts de característica, **però es confondrà**. En haver-hi molts punts idèntics, no sabrà exactament a quina part de la imatge està apuntant la càmera.
* ❌ **Malament:** Taulers d'escacs, lunars, façanes d'edificis uniformes.
* ✅ **Bé:** Imatges asimètriques i úniques en cadascun dels seus quadrants.

### 4. Distribució uniforme
Els teus punts de característica han d'estar repartits per tota la imatge. Si tens un llenç blanc amb un logotip molt detallat només a la cantonada inferior esquerra, el rastreig es perdrà fàcilment si la càmera no enfoca exactament aquesta cantonada.

---

## 2.2 Compilar la Imatge (Target Compiler)

Un cop triada la teva imatge:
1. Vés a l'eina oficial: [MindAR Target Compiler](https://hiukim.github.io/mind-ar-js-doc/tools/compile)
2. Puja la teva imatge. L'eina la processarà i **et mostrarà els punts de característica que ha detectat** sobre la teva imatge. *Aquesta és la prova de foc! Revisa visualment si hi ha suficients punts i si estan ben distribuïts.*
3. Descarrega l'arxiu generat (`.mind`).

Guarda aquest arxiu a la teva carpeta `assets/` (per exemple, `assets/targets.mind`).

---

## 2.3 Codi A-Frame condensat

Com que ja coneixes A-Frame, integrar MindAR només requereix carregar els seus scripts i usar el component `mindar-image` a `<a-scene>`. Aquí tens l'estructura essencial:

```html
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <script src="https://aframe.io/releases/1.8.0/aframe.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/mind-ar@1.2.5/dist/mindar-image-aframe.prod.js"></script>
  </head>
  <body>
    <!-- 1. Inicialitzar MindAR apuntant al nostre arxiu compilat -->
    <a-scene mindar-image="imageTargetSrc: ./assets/targets.mind;" color-space="sRGB" renderer="colorManagement: true, physicallyCorrectLights" vr-mode-ui="enabled: false" device-orientation-permission-ui="enabled: false">
      
      <a-camera position="0 0 0" look-controls="enabled: false"></a-camera>
      
      <!-- 2. Assignar el contingut a l'índex de la imatge (0 és la primera imatge) -->
      <a-entity mindar-image-target="targetIndex: 0">
        <!-- 3. Col·loca aquí el teu contingut 3D d'A-Frame -->
        <a-box color="red" position="0 0 0" scale="0.5 0.5 0.5"></a-box>
      </a-entity>
      
    </a-scene>
  </body>
</html>
```

Obre aquest arxiu amb el teu servidor local, apunta la càmera a la teva imatge física, i el cub vermell hauria d'aparèixer ancorat a ella de forma estable!

---

➡️ **[Següent: 3. Rastreig Facial](3-Rastreo-Facial-ca)**
⬅️ **[Anterior: 1. Preparació de l'Entorn](1-Preparacion-del-Entorno-ca)**