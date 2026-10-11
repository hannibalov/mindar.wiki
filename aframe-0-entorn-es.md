Paso anterior: [<<<Home A-Frame](aframe-Home-es)

<h1>Preparación del entorno:</h1>

Antes de comenzar a escribir escenas en A-Frame, necesitamos disponer de un par de herramientas básicas de desarrollo web. Ambas son completamente gratuitas, estándar y muy fáciles de utilizar.

## 1. El Editor de Código (Visual Studio Code)

Para escribir código HTML y JavaScript, se recomienda usar un editor moderno que coloree la sintaxis y facilite la detección de errores.

Recomendamos **Visual Studio Code (VS Code)**:
- **Descárgalo aquí:** [Visual Studio Code](https://code.visualstudio.com/)
- La instalación es la habitual de cualquier aplicación en tu sistema operativo.

## 2. Un Servidor Local (Live Server)

**Esto es muy importante:** Si intentas abrir tu archivo `.html` haciendo doble clic desde el explorador de archivos (usando el protocolo `file://`), los navegadores web modernos bloquearán por seguridad (política CORS) la carga de modelos 3D (`.gltf`, `.obj`), texturas e imágenes externas, y no permitirán probar adecuadamente el modo inmersivo de Realidad Virtual / WebXR.

Para que el navegador permita cargar todos estos recursos, debemos servir el archivo desde un servidor web local. En VS Code, la forma más sencilla es usar la extensión **Live Server**.

### Cómo instalar Live Server:
1. Abre Visual Studio Code.
2. En la barra lateral izquierda, haz clic en el icono de **Extensiones** (icono de cuatro bloques).
3. Escribe en el buscador: `Live Server`.
4. Selecciona la extensión creada por *Ritwick Dey* y haz clic en **Instalar**.

*💡 ¿Cómo se usa?* Cuando tengas tu archivo HTML abierto en VS Code, haz clic derecho sobre el editor y selecciona **"Open with Live Server"** (o pulsa el botón *"Go Live"* en la barra inferior). Se abrirá automáticamente tu navegador y recargará la página en tiempo real cada vez que guardes cambios.

## 3. Estructura de carpetas recomendada

Para organizar adecuadamente tus proyectos con A-Frame, es recomendable mantener una estructura ordenada como esta:

- `index.html` (tu archivo principal con la escena de A-Frame)
- `assets/` (carpeta donde guardarás texturas, imágenes y modelos 3D)

Puedes encontrar todos los recursos y modelos utilizados a lo largo de este tutorial listos para descargar en la carpeta [assets/ del repositorio](https://github.com/hannibalov/mindar/tree/main/assets), así como los ejemplos completos montados en la carpeta [aframe/](https://github.com/hannibalov/mindar/tree/main/aframe).

---

**Próximo paso:** [Escena>>>](aframe-1-escena-es)
