# 3. Interactivitat i Animació

Tenir un model 3D estàtic a la pantalla està bé, però afegir animacions i fer que responguin quan els toquem converteix l'experiència en una cosa molt més completa.

## 4.1 Reproduir animacions de Models 3D

Molts models descarregables `.gltf` o `.glb` vénen amb animacions incorporades de fàbrica (per exemple, un animal caminant, un ocell movent les ales, un motor girant). A A-Frame, per reproduir aquestes animacions, necessitem importar un script addicional que gestiona la línia de temps.

Afegeix aquest script al teu `<head>`, just a sota dels d'A-Frame i MindAR:
```html
<script src="https://cdn.jsdelivr.net/gh/donmccurdy/aframe-extras@v7.0.0/dist/aframe-extras.min.js"></script>
```

Després, en el lloc del teu model 3D, afegeix l'atribut `animation-mixer`:

```html
<a-gltf-model src="#ocell" animation-mixer></a-gltf-model>
```
Amb aquest simple pas, si el teu model inclou animacions en el seu arxiu, començaran a reproduir-se en bucle automàticament tan bon punt l'objecte aparegui en escena.

## 4.2 Afegir Interactivitat (Fer clic sobre els models)

Perquè l'usuari pugui fer clic amb el ratolí (o tocar la pantalla amb el dit al seu mòbil) sobre l'objecte 3D virtual, necessitem incloure un element anomenat "raycaster". Bàsicament simula un raig invisible que surt de la càmera fins on toquem per detectar quins objectes colpeja.

**Pas 1:** Configura la teva càmera per detectar tocs a la pantalla, actualitzant la línia del `<a-camera>`:
```html
<a-camera position="0 0 0" look-controls="enabled: false" cursor="fuse: false; rayOrigin: mouse;" raycaster="far: 10000; objects: .interactiu"></a-camera>
```

**Pas 2:** Dóna-li la classe que has especificat (`interactiu`) als models 3D sobre els quals voldràs fer clic:
```html
<a-gltf-model src="#elMeuModel" class="interactiu" position="0 0 0"></a-gltf-model>
```

**Pas 3:** Crea un petit script de JavaScript i posa'l just abans de tancar l'etiqueta `</body>` del teu arxiu, per capturar l'esdeveniment de clic:

```html
<script>
  document.addEventListener("DOMContentLoaded", function() {
    // Busquem el nostre model que té la classe
    const elMeuModel = document.querySelector('.interactiu');
    
    // Li diem què fer quan escolti un clic
    elMeuModel.addEventListener('click', function() {
      // En aquest cas, obrirà una pàgina web.
      window.open('https://www.google.com', '_blank');
    });
  });
</script>
```

Ara el teu model 3D actuarà com un botó virtual! Pots utilitzar la mateixa lògica amb JavaScript per fer el que vulguis: obrir el teu portafoli personal, redirigir a una pàgina de compra, mostrar un text a la pantalla, reproduir un arxiu d'àudio o canviar el color del model.

---

🌐 **[Publicació: Publicar el Projecte (Tutorial d'A-Frame)](aframe-8-publicacio-ca)**
⬅️ **[Anterior: 2. Rastreig Facial](2-Rastreo-Facial-ca)**
🏠 **[Tornar a l'Inici](Home-ca)**
