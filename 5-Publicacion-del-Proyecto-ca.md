# 5. Publicació del Projecte

Un cop tinguis la teva experiència de Realitat Augmentada funcionant localment al teu ordinador, l'últim pas lògic és pujar-la a internet. Això et permetrà ensenyar-la a tothom sense que hagin d'instal·lar res.

## 5.1 La importància de l'HTTPS

**Hi ha un requisit indispensable:** Perquè els navegadors dels telèfons mòbils (Google Chrome, Safari d'iOS, etc.) donin permís a una pàgina web per accedir a la càmera frontal o posterior, la web **HA DE** ser segura i usar un certificat SSL. Això vol dir que l'adreça de la teva pàgina ha de començar per `https://` i no simplement per `http://`. 

Afortunadament, avui en dia existeixen molts serveis d'allotjament de pàgines web estàtiques gratuïts que configuren automàticament certificats HTTPS.

## 5.2 Publicar usant GitHub Pages (El mètode recomanat)

Atès que molt probablement aquest tutorial estigui allotjat en un repositori de GitHub, la manera més directa i sense complicacions d'allotjar el teu projecte és usant **GitHub Pages**.

### Instruccions per publicar:
1. Assegura't de tenir un compte de GitHub i haver creat un repositori per al teu codi.
2. Puja tots els arxius del teu projecte (`index.html`, i els recursos 3D i imatges a les teves subcarpetes, per exemple `assets/`) a la branca principal del teu repositori.
3. A la interfície web del teu repositori de GitHub, dirigeix-te a la pestanya **Settings** (Configuració) localitzada a la barra superior.
4. Al menú de navegació de la part esquerra, llisca cap avall i fes clic a **Pages**.
5. On posa **Source** (o Build and deployment > Branch), desplega el selector que diu *None* i tria la teva branca principal (habitualment anomenada **main** o **master**).
6. Deixa la carpeta com `/root` i prem **Save** (Guardar).

Espera un o dos minuts. Si refresques la pàgina, GitHub Pages et mostrarà un missatge indicant que el teu lloc està publicat, amb un enllaç que tindrà el format: `https://[el-teu-nom-d-usuari].github.io/[nom-del-repositori]/`

## 5.3 Comparteix amb facilitat (Generar un QR)

En Realitat Augmentada, la fricció és el teu enemic. No has de demanar als teus usuaris que escriguin al mòbil un enllaç de Github llarguíssim amb lletres i números.

Per facilitar-ho enormement:
1. Copia la teva URL segura de Github Pages.
2. Vés a un generador de codis gratuït a internet (com *QRCode Monkey* o similars).
3. Enganxa la teva URL i descarrega la imatge resultant.

Aquest codi QR és l'únic que l'usuari necessita. Pots incloure'l en una diapositiva de presentació, en una targeta de negocis impresa o en una web corporativa. Els usuaris només faran servir la càmera del seu telèfon mòbil estàndard per apuntar al QR i la teva experiència AR es llançarà automàticament al seu navegador en només segons.

---

⬅️ **[Anterior: 4. Interactivitat i Animació](4-Interactividad-y-Animacion-ca)**
🏠 **[Tornar a l'Inici](Home-ca)**
