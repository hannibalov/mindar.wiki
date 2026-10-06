# 1. Preparación del Entorno

Antes de comenzar a escribir código, necesitamos instalar un par de herramientas básicas que nos facilitarán mucho el trabajo. No te preocupes, todas son gratuitas y ampliamente utilizadas en el mundo del desarrollo web.

## 1.1 El Editor de Código (Visual Studio Code)

Necesitamos un programa para escribir nuestros archivos de texto (HTML y JavaScript). Aunque en teoría podrías usar el Bloc de notas, un editor moderno colorea el texto para evitar errores y tiene atajos útiles.

Recomendamos usar **Visual Studio Code (VS Code)**.
- **Descárgalo aquí:** [Visual Studio Code](https://code.visualstudio.com/)
- La instalación es la estándar (siguiente, siguiente, aceptar).

## 1.2 Un Servidor Local (Live Server)

**Esto es muy importante:** Por razones de seguridad, los navegadores web modernos no te permiten acceder a la cámara de tu ordenador o cargar modelos 3D si simplemente haces doble clic en un archivo `.html` desde tus carpetas.

Para que el navegador nos dé permiso de usar la cámara, debemos simular que el archivo está alojado en un servidor web real. Para esto usaremos una extensión de VS Code llamada **Live Server**.

### Cómo instalar Live Server:
1. Abre Visual Studio Code.
2. En la barra lateral izquierda, haz clic en el icono de **Extensiones** (son cuatro cuadrados que forman uno más grande).
3. En el buscador, escribe `Live Server`.
4. Busca la que está creada por *Ritwick Dey* y pulsa **Instalar**.

*💡 ¿Cómo se usa?* Cuando tengas tu archivo HTML abierto, simplemente harás clic derecho sobre el código y seleccionarás **"Open with Live Server"**. Se abrirá tu navegador y podrás ver los cambios al instante cada vez que guardes el archivo.

## 1.3 Recursos necesarios
Como ya tienes experiencia previa con HTML y A-Frame, el flujo de trabajo te resultará muy familiar. Solo asegúrate de tener una carpeta de proyecto bien estructurada, por ejemplo:
- `index.html` (tu código principal)
- `assets/` (donde guardaremos los modelos 3D y los archivos `.mind`)

---

➡️ **[Siguiente: 2. Rastreo de Imágenes](2-Rastreo-de-Imagenes)**
⬅️ **[Anterior: Inicio](Home)**
