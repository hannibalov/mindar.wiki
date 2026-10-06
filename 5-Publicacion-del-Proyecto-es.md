# 5. Publicación del Proyecto

Una vez que tengas tu experiencia de Realidad Aumentada funcionando localmente en tu ordenador, el último paso lógico es subirla a internet. Esto te permitirá enseñarla a todo el mundo sin que tengan que instalar nada.

## 5.1 La importancia del HTTPS

**Hay un requisito indispensable:** Para que los navegadores de los teléfonos móviles (Google Chrome, Safari de iOS, etc.) den permiso a una página web para acceder a la cámara frontal o trasera, la web **DEBE** ser segura, y usar un certificado SSL. Esto significa que la dirección de tu página tiene que empezar por `https://` y no simplemente por `http://`. 

Afortunadamente, hoy en día existen muchos servicios de alojamiento de páginas web estáticas gratuitos que configuran automáticamente certificados HTTPS.

## 5.2 Publicar usando GitHub Pages (El método recomendado)

Ya que muy probablemente este tutorial esté alojado en un repositorio de GitHub, la manera más directa y sin complicaciones de alojar tu proyecto es usando **GitHub Pages**.

### Instrucciones para publicar:
1. Asegúrate de tener una cuenta de GitHub y haber creado un repositorio para tu código.
2. Sube todos los archivos de tu proyecto (`index.html`, y los recursos 3D e imágenes en tus subcarpetas, por ejemplo `assets/`) a la rama principal de tu repositorio.
3. En la interfaz web de tu repositorio de GitHub, dirígete a la pestaña **Settings** (Configuración) localizada en la barra superior.
4. En el menú de navegación de la parte izquierda, desliza hacia abajo y haz clic en **Pages**.
5. Donde pone **Source** (o Build and deployment > Branch), despliega el selector que dice *None* y elige tu rama principal (habitualmente llamada **main** o **master**).
6. Deja la carpeta como `/root` y pulsa **Save** (Guardar).

Espera uno o dos minutos. Si refrescas la página, GitHub Pages te mostrará un mensaje indicando que tu sitio está publicado, con un enlace que tendrá el formato: `https://[tu-nombre-de-usuario].github.io/[nombre-del-repositorio]/`

## 5.3 Comparte con facilidad (Generar un QR)

En Realidad Aumentada, la fricción es tu enemigo. No debes pedir a tus usuarios que escriban en el móvil un enlace de Github larguísimo con letras y números.

Para facilitarlo enormemente:
1. Copia tu URL segura de Github Pages.
2. Ve a un generador de códigos gratuito en internet (como *QRCode Monkey* o similares).
3. Pega tu URL y descarga la imagen resultante.

Este código QR es lo único que el usuario necesita. Puedes incluirlo en una diapositiva de presentación, en una tarjeta de negocios impresa o en una web corporativa. Los usuarios solo usarán la cámara de su teléfono móvil estándar para apuntar al QR y tu experiencia AR se lanzará automáticamente en su navegador en apenas segundos.

---

⬅️ **[Anterior: 4. Interactividad y Animación](4-Interactividad-y-Animacion)**
🏠 **[Volver al Inicio](Home)**
