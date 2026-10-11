Pas anterior: [<<<Ús d'iframe](aframe-7-iframe-ca)

<h1>Publicació del projecte:</h1>

Un cop tinguis la teva escena d'A-Frame funcionant localment al teu ordinador, el pas lògic és publicar-la a internet perquè tothom pugui visitar-la des del seu navegador, ordinador, telèfon mòbil o visor de Realitat Virtual (HMD) sense necessitat d'instal·lar res.

## La importància de l'HTTPS

**Hi ha un requisit indispensable:** Perquè els navegadors web (tant en dispositius mòbils com en visors VR) permetin funcions avançades com el mode immersiu de Realitat Virtual / WebXR, l'ús de sensors de moviment (giroscopi i acceleròmetre) o l'accés a la càmera en experiències de Realitat Augmentada, la pàgina web **HA DE** servir-se sota una connexió segura (amb certificat SSL). Això vol dir que l'adreça de la teva pàgina ha de començar per `https://` i no simplement per `http://`.

Afortunadament, avui dia existeixen serveis gratuïts d'allotjament web estàtic que configuren certificats HTTPS de manera automàtica.

## Publicar usant GitHub Pages (El mètode recomanat)

Una de les maneres més directes, còmodes i estàndard d'allotjar el teu projecte web és utilitzant **GitHub Pages**.

### Instruccions pas a pas per publicar:

#### 1. Crear el repositori a GitHub
1. Inicia sessió a [GitHub](https://github.com/) i fes clic a **New** per crear un nou repositori.
2. Posa-li un nom (per exemple, `el-meu-projecte-ar`).
3. **Molt important:** Assegura't de marcar el repositori com a **Public** (Públic). En els comptes gratuïts de GitHub, GitHub Pages només funciona en repositoris públics.
4. Fes clic a **Create repository**.

#### 2. Preparar els fitxers del projecte
Abans de pujar el teu projecte, assegura't de complir aquestes tres regles d'or:
* **Fitxer principal:** La teva escena principal s'ha d'anomenar obligatòriament `index.html` i estar a l'arrel de la carpeta (no dins de subcarpetes). Si té un altre nom, el navegador mostrarà un error 404 en entrar-hi.
* **Rutes relatives:** Al teu codi HTML, totes les crides a imatges i models han d'utilitzar rutes relatives (per exemple: `src="./assets/model.glb"` o `src="oxid.png"`). Mai utilitzis rutes absolutes que comencin per barra (com `/assets/...`) ni rutes locals del teu disc dur (`C:/...` o `file:///...`).
* **Majúscules i minúscules:** Els servidors de GitHub distingeixen estrictament entre majúscules i minúscules. Si la teva carpeta es diu `assets/`, al teu HTML ha de figurar en minúscules.

#### 3. Pujar els fitxers a GitHub
Pots triar qualsevol d'aquests dos mètodes:

* **Opció A: Des del web de GitHub (sense comandes)**
  1. A la pàgina del teu repositori acabat de crear a GitHub, fes clic a l'enllaç **"uploading an existing file"** (o al menú superior **Add file > Upload files**).
  2. Arrossega i deixa anar des del teu explorador d'arxius el fitxer `index.html` i la carpeta `assets/` amb tots els teus models i textures.
  3. A la part inferior, fes clic al botó verd **Commit changes**.

* **Opció B: Des del terminal amb Git (comandes essencials)**
  Si tens Git instal·lat i prefereixes utilitzar el terminal (o la consola integrada de VS Code obrint-la amb ``Ctrl + ` `` o `Cmd + J`):
  ```bash
  # 1. Inicialitzar el repositori a la carpeta del teu projecte (només el primer cop)
  git init

  # 2. Afegir tots els fitxers
  git add .

  # 3. Guardar el primer punt de control
  git commit -m "Primera versió del meu projecte"

  # 4. Assegurar que la branca principal es digui main
  git branch -M main

  # 5. Connectar amb el teu repositori a GitHub (substitueix per la URL del teu repositori)
  git remote add origin https://github.com/[el-teu-usuari]/[el-teu-repositori].git

  # 6. Pujar els teus fitxers a GitHub
  git push -u origin main
  ```
  *(💡 Per pujar canvis que facis en el futur, només et caldrà executar: `git add .`, `git commit -m "missatge"` i `git push`).*

#### 4. Activar GitHub Pages
1. Entra a la pestanya **Settings** (Configuració) a la barra superior del teu repositori.
2. Al menú de navegació lateral esquerre, fes clic a **Pages**.
3. A la secció **Build and deployment**:
   - A **Source**, assegura't que estigui seleccionat **Deploy from a branch**.
   - A **Branch**, selecciona la teva branca principal (**main** o **master**).
   - A la carpeta, deixa seleccionat **/ (root)**.
   - Fes clic al botó **Save** (Desar).

Espera entre 1 i 2 minuts. En refrescar la pàgina, GitHub Pages et mostrarà un missatge indicant que el teu lloc web està publicat (*"Your site is live at..."*), juntament amb un enllaç públic amb format:  
`https://[el-teu-usuari].github.io/[nom-del-repositori]/`

## Comparteix amb facilitat (Generar un codi QR)

Escriure una adreça URL llarga al navegador d'un mòbil o teclejar-la dins del navegador d'unes ulleres VR pot resultar incòmode:
1. Copia la URL pública generada per GitHub Pages.
2. Utilitza un generador de codis QR gratuït a internet (com ara *QRCode Monkey* o similars).
3. Enganxa la teva URL i descarrega la imatge del codi QR resultant.

Amb aquest codi QR, qualsevol usuari només haurà d'apuntar amb la càmera del seu telèfon mòbil o visor compatible per obrir directament la teva experiència WebXR / A-Frame en qüestió de segons.

---

**Fi del tutorial**
[<<<Tornar a l'índex](aframe-Home-ca)
