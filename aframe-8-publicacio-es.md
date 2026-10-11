Paso anterior: [<<<Uso de iframe](aframe-7-iframe-es)

<h1>Publicación del proyecto:</h1>

Una vez que tengas tu escena de A-Frame funcionando localmente en tu ordenador, el paso lógico es publicarla en internet para que cualquiera pueda visitarla desde su navegador, ordenador, teléfono móvil o visor de Realidad Virtual (HMD) sin necesidad de instalar nada.

## La importancia del HTTPS

**Hay un requisito indispensable:** Para que los navegadores web (tanto en dispositivos móviles como en visores VR) permitan funciones avanzadas como el modo inmersivo de Realidad Virtual / WebXR, el uso de sensores de movimiento (giroscopio y acelerómetro) o el acceso a la cámara en experiencias de Realidad Aumentada, la página web **DEBE** servirse bajo una conexión segura (con certificado SSL). Esto significa que la dirección de tu página debe empezar por `https://` y no simplemente por `http://`.

Afortunadamente, hoy en día existen servicios gratuitos de alojamiento web estático que configuran certificados HTTPS de manera automática.

## Publicar usando GitHub Pages (El método recomendado)

Una de las formas más directas, cómodas y estándar de alojar tu proyecto web es utilizando **GitHub Pages**.

### Instrucciones paso a paso para publicar:

#### 1. Crear el repositorio en GitHub
1. Inicia sesión en [GitHub](https://github.com/) y haz clic en **New** para crear un nuevo repositorio.
2. Asígnale un nombre (por ejemplo, `mi-proyecto-ar`).
3. **Muy importante:** Asegúrate de marcar el repositorio como **Public** (Público). En las cuentas gratuitas de GitHub, GitHub Pages solo funciona en repositorios públicos.
4. Haz clic en **Create repository**.

#### 2. Preparar los archivos del proyecto
Antes de subir tu proyecto, asegúrate de cumplir estas tres reglas de oro:
* **Archivo principal:** Tu escena principal debe llamarse obligatoriamente `index.html` y estar en la raíz de la carpeta (no dentro de subcarpetas). Si tiene otro nombre, el navegador mostrará un error 404 al entrar.
* **Rutas relativas:** En tu código HTML, todas las llamadas a imágenes y modelos deben usar rutas relativas (por ejemplo: `src="./assets/modelo.glb"` o `src="oxid.png"`). Nunca uses rutas absolutas que comiencen por barra (como `/assets/...`) ni rutas locales de tu disco duro (`C:/...` o `file:///...`).
* **Mayúsculas y minúsculas:** Los servidores de GitHub distinguen estrictamente entre mayúsculas y minúsculas. Si tu carpeta se llama `assets/`, en tu HTML debe figurar en minúsculas.

#### 3. Subir los archivos a GitHub
Puedes elegir cualquiera de estos dos métodos:

* **Opción A: Desde la web de GitHub (sin comandos)**
  1. En la página de tu repositorio recién creado en GitHub, haz clic en el enlace **"uploading an existing file"** (o en el menú superior **Add file > Upload files**).
  2. Arrastra y suelta desde tu explorador de archivos el archivo `index.html` y la carpeta `assets/` con todos tus modelos y texturas.
  3. En la parte inferior, haz clic en el botón verde **Commit changes**.

* **Opción B: Desde la terminal con Git (comandos esenciales)**
  Si tienes Git instalado y prefieres usar la terminal (o la consola integrada de VS Code abriéndola con ``Ctrl + ` `` o `Cmd + J`):
  ```bash
  # 1. Inicializar el repositorio en la carpeta de tu proyecto (solo la primera vez)
  git init

  # 2. Añadir todos los archivos
  git add .

  # 3. Guardar el primer punto de control
  git commit -m "Primera versión de mi proyecto"

  # 4. Asegurar que la rama principal se llame main
  git branch -M main

  # 5. Conectar con tu repositorio en GitHub (sustituye por la URL de tu repositorio)
  git remote add origin https://github.com/[tu-usuario]/[tu-repositorio].git

  # 6. Subir tus archivos a GitHub
  git push -u origin main
  ```
  *(💡 Para subir cambios que hagas en el futuro, solo necesitarás ejecutar: `git add .`, `git commit -m "mensaje"` y `git push`).*

#### 4. Activar GitHub Pages
1. Entra en la pestaña **Settings** (Configuración) en la barra superior de tu repositorio.
2. En el menú de navegación lateral izquierdo, haz clic en **Pages**.
3. En la sección **Build and deployment**:
   - En **Source**, asegúrate de que esté seleccionado **Deploy from a branch**.
   - En **Branch**, selecciona tu rama principal (**main** o **master**).
   - En la carpeta, deja seleccionado **/ (root)**.
   - Haz clic en el botón **Save** (Guardar).

Espera entre 1 y 2 minutos. Al refrescar la página, GitHub Pages te mostrará un mensaje indicando que tu sitio web está publicado (*"Your site is live at..."*), junto con un enlace público con formato:  
`https://[tu-usuario].github.io/[nombre-del-repositorio]/`

## Comparte con facilidad (Generar un código QR)

Escribir una dirección URL larga en el navegador de un móvil o teclearla dentro del navegador de unas gafas VR puede resultar incómodo:
1. Copia la URL pública generada por GitHub Pages.
2. Utiliza un generador de códigos QR gratuito en internet (como *QRCode Monkey* o similares).
3. Pega tu URL y descarga la imagen del código QR resultante.

Con este código QR, cualquier usuario solo tendrá que apuntar con la cámara de su teléfono móvil o visor compatible para abrir directamente tu experiencia WebXR / A-Frame en cuestión de segundos.

---

**Fin del tutorial**
[<<<Regresar al índice](aframe-Home-es)
