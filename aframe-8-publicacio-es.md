Paso anterior: [<<<Uso de iframe](aframe-7-iframe-es)

<h1>Publicación del proyecto:</h1>

Una vez que tengas tu escena de A-Frame funcionando localmente en tu ordenador, el paso lógico es publicarla en internet para que cualquiera pueda visitarla desde su navegador, ordenador, teléfono móvil o visor de Realidad Virtual (HMD) sin necesidad de instalar nada.

## La importancia del HTTPS

**Hay un requisito indispensable:** Para que los navegadores web (tanto en dispositivos móviles como en visores VR) permitan funciones avanzadas como el modo inmersivo de Realidad Virtual / WebXR, el uso de sensores de movimiento (giroscopio y acelerómetro) o el acceso a la cámara en experiencias de Realidad Aumentada, la página web **DEBE** servirse bajo una conexión segura (con certificado SSL). Esto significa que la dirección de tu página debe empezar por `https://` y no simplemente por `http://`.

Afortunadamente, hoy en día existen servicios gratuitos de alojamiento web estático que configuran certificados HTTPS de manera automática.

## Publicar usando GitHub Pages (El método recomendado)

Una de las formas más directas, cómodas y estándar de alojar tu proyecto web es utilizando **GitHub Pages**.

### Instrucciones para publicar:
1. Asegúrate de tener una cuenta en [GitHub](https://github.com/) y crea un repositorio para tu proyecto.
2. Sube todos los archivos de tu proyecto (`index.html`, imágenes, modelos 3D y recursos en carpetas como `assets/`) a la rama principal de tu repositorio.
3. En la interfaz web de tu repositorio en GitHub, entra en la pestaña **Settings** (Configuración) en la barra superior.
4. En el menú de navegación lateral izquierdo, haz clic en **Pages**.
5. En la sección **Build and deployment > Branch**, selecciona tu rama principal (habitualmente **main** o **master**).
6. Deja la carpeta como `/root` y pulsa **Save** (Guardar).

Espera un par de minutos. Al refrescar la página, GitHub Pages te mostrará un mensaje indicando que tu sitio web está publicado, junto con un enlace público con formato: `https://[tu-usuario].github.io/[nombre-del-repositorio]/`

## Comparte con facilidad (Generar un código QR)

Escribir una dirección URL larga en el navegador de un móvil o teclearla dentro del navegador de unas gafas VR puede resultar incómodo:
1. Copia la URL pública generada por GitHub Pages.
2. Utiliza un generador de códigos QR gratuito en internet (como *QRCode Monkey* o similares).
3. Pega tu URL y descarga la imagen del código QR resultante.

Con este código QR, cualquier usuario solo tendrá que apuntar con la cámara de su teléfono móvil o visor compatible para abrir directamente tu experiencia WebXR / A-Frame en cuestión de segundos.

---

**Fin del tutorial**
[<<<Regresar al índice](aframe-Home-es)
