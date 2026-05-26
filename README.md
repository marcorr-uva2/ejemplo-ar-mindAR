# ARjs - Demo de MindAR + A-Frame

Proyecto de realidad aumentada basada en imagen (image tracking) usando MindAR y A-Frame.

La escena principal está en [index.html](index.html), usa [targets2.mind](targets2.mind) como fuente de targets y carga un modelo GLB desde la carpeta [models](models).

## Estructura del proyecto

- [index.html](index.html): escena AR principal.
- [targets.mind](targets.mind): archivo de targets alternativo.
- [targets2.mind](targets2.mind): archivo de targets en uso actual.
- [ar-marker.jpg](ar-marker.jpg): imagen auxiliar usada en la escena.
- [models/canon.glb](models/canon.glb): modelo GLB configurado actualmente.
- [models/prueba.glb](models/prueba.glb): modelo GLB alternativo.

## Requisitos

- Navegador moderno con soporte WebXR/WebRTC (Chrome/Edge/Safari móvil actualizados).
- Permisos de cámara habilitados.
- Servir por HTTP/HTTPS (no abrir el HTML directamente con file://).

## Ejecutar en local

Puedes usar cualquier servidor estático. Ejemplos:

### Opción 1: VS Code Live Server

1. Abre [index.html](index.html).
2. Inicia "Open with Live Server".
3. Prueba en el navegador en http://localhost:5500.

### Opción 2: Python

```powershell
python -m http.server 5500
```

Luego abre http://localhost:5500.

## Probar en móvil con ngrok

Si quieres acceder desde móvil y tu servidor local está en 5500:

```powershell
ngrok http 5500
```

1. Abre la URL HTTPS que te da ngrok en el móvil.
2. Acepta permisos de cámara.
3. Enfoca el marcador correspondiente al target configurado.

## Configuración actual

En [index.html](index.html):

- Target source: `./targets2.mind`
- Target index: `0`
- Modelo cargado: `./models/canon.glb`

## Cambiar modelo GLB

Edita el `src` del asset en [index.html](index.html):

```html
<a-asset-item id="modelo1" src="./models/canon.glb"></a-asset-item>
```

Por ejemplo, para usar el otro modelo:

```html
<a-asset-item id="modelo1" src="./models/prueba.glb"></a-asset-item>
```

## Cambiar target

Para usar otro índice de marcador dentro del mismo archivo .mind:

```html
<a-entity id="target0" mindar-image-target="targetIndex: 0">
```

Cámbialo a `1`, `2`, etc., según el orden con el que se compiló el archivo `.mind`.


