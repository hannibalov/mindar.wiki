Pas anterior: [<<<Ús d'iframe](aframe-7-iframe-ca)

<h1>Publicació del projecte:</h1>

Un cop tinguis la teva escena d'A-Frame funcionant localment al teu ordinador, el pas lògic és publicar-la a internet perquè tothom pugui visitar-la des del seu navegador, ordinador, telèfon mòbil o visor de Realitat Virtual (HMD) sense necessitat d'instal·lar res.

## La importància de l'HTTPS

**Hi ha un requisit indispensable:** Perquè els navegadors web (tant en dispositius mòbils com en visors VR) permetin funcions avançades com el mode immersiu de Realitat Virtual / WebXR, l'ús de sensors de moviment (giroscopi i acceleròmetre) o l'accés a la càmera en experiències de Realitat Augmentada, la pàgina web **HA DE** servir-se sota una connexió segura (amb certificat SSL). Això vol dir que l'adreça de la teva pàgina ha de començar per `https://` i no simplement per `http://`.

Afortunadament, avui dia existeixen serveis gratuïts d'allotjament web estàtic que configuren certificats HTTPS de manera automàtica.

## Publicar usant GitHub Pages (El mètode recomanat)

Una de les maneres més directes, còmodes i estàndard d'allotjar el teu projecte web és utilitzant **GitHub Pages**.

### Instruccions per publicar:
1. Assegura't de tenir un compte a [GitHub](https://github.com/) i crea un repositori per al teu projecte.
2. Puja tots els fitxers del teu projecte (`index.html`, imatges, models 3D i recursos en carpetes com `assets/`) a la branca principal del teu repositori.
3. A la interfície web del teu repositori a GitHub, entra a la pestanya **Settings** (Configuració) a la barra superior.
4. Al menú de navegació lateral esquerre, fes clic a **Pages**.
5. A la secció **Build and deployment > Branch**, selecciona la teva branca principal (habitualment **main** o **master**).
6. Deixa la carpeta com `/root` i prem **Save** (Desar).

Espera un parell de minuts. En refrescar la pàgina, GitHub Pages et mostrarà un missatge indicant que el teu lloc web està publicat, juntament amb un enllaç públic amb format: `https://[el-teu-usuari].github.io/[nom-del-repositori]/`

## Comparteix amb facilitat (Generar un codi QR)

Escriure una adreça URL llarga al navegador d'un mòbil o teclejar-la dins del navegador d'unes ulleres VR pot resultar incòmode:
1. Copia la URL pública generada per GitHub Pages.
2. Utilitza un generador de codis QR gratuït a internet (com ara *QRCode Monkey* o similars).
3. Enganxa la teva URL i descarrega la imatge del codi QR resultant.

Amb aquest codi QR, qualsevol usuari només haurà d'apuntar amb la càmera del seu telèfon mòbil o visor compatible per obrir directament la teva experiència WebXR / A-Frame en qüestió de segons.

---

**Fi del tutorial**
[<<<Tornar a l'índex](aframe-Home-ca)
