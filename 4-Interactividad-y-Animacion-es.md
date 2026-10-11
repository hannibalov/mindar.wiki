# 4. Interactividad y Animación

Tener un modelo 3D estático en pantalla está bien, pero añadir animaciones y hacer que respondan cuando los tocamos convierte la experiencia en algo mucho más completo.

## 4.1 Reproducir animaciones de Modelos 3D

Muchos modelos descargables `.gltf` o `.glb` vienen con animaciones incorporadas de fábrica (por ejemplo, un animal caminando, un pájaro moviendo las alas, un motor girando). En A-Frame, para reproducir estas animaciones, necesitamos importar un script adicional que maneja la línea de tiempo.

Añade este script en tu `<head>`, justo debajo de los de A-Frame y MindAR:
```html
<script src="https://cdn.jsdelivr.net/gh/donmccurdy/aframe-extras@v7.0.0/dist/aframe-extras.min.js"></script>
```

Luego, en el lugar de tu modelo 3D, añade el atributo `animation-mixer`:

```html
<a-gltf-model src="#pajaro" animation-mixer></a-gltf-model>
```
Con ese simple paso, si tu modelo incluye animaciones en su archivo, se empezarán a reproducir en bucle automáticamente en cuanto el objeto aparezca en escena.

## 4.2 Añadir Interactividad (Hacer clic sobre los modelos)

Para que el usuario pueda hacer clic con el ratón (o tocar la pantalla con el dedo en su móvil) sobre el objeto 3D virtual, necesitamos incluir un elemento llamado "raycaster". Básicamente simula un rayo invisible que sale de la cámara hasta donde tocamos para detectar qué objetos golpea.

**Paso 1:** Configura tu cámara para detectar toques en pantalla, actualizando la línea del `<a-camera>`:
```html
<a-camera position="0 0 0" look-controls="enabled: false" cursor="fuse: false; rayOrigin: mouse;" raycaster="far: 10000; objects: .interactivo"></a-camera>
```

**Paso 2:** Dale la clase que especificaste (`interactivo`) a los modelos 3D sobre los que vas a querer hacer clic:
```html
<a-gltf-model src="#miModelo" class="interactivo" position="0 0 0"></a-gltf-model>
```

**Paso 3:** Crea un pequeño script de JavaScript y ponlo justo antes de cerrar la etiqueta `</body>` de tu archivo, para capturar el evento de clic:

```html
<script>
  document.addEventListener("DOMContentLoaded", function() {
    // Buscamos nuestro modelo que tiene la clase
    const miModelo = document.querySelector('.interactivo');
    
    // Le decimos qué hacer cuando escuche un click
    miModelo.addEventListener('click', function() {
      // En este caso, abrirá una página web.
      window.open('https://www.google.com', '_blank');
    });
  });
</script>
```

¡Ahora tu modelo 3D actuará como un botón virtual! Puedes usar la misma lógica con JavaScript para hacer lo que quieras: abrir tu portafolio personal, redirigir a una página de compra, mostrar un texto en pantalla, reproducir un archivo de audio o cambiar el modelo de color.

---

🌐 **[Publicación: Publicar el Proyecto (Tutorial A-Frame)](aframe-8-publicacio-es)**
⬅️ **[Anterior: 3. Rastreo Facial](3-Rastreo-Facial-es)**
🏠 **[Volver al Inicio](Home-es)**
