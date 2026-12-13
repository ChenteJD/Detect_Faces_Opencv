![Detect Faces OpenCV](portada-detect-faces.webp)

# Detect Faces OpenCV

Detección de rostros humanos en tiempo real con la cámara, usando OpenCV en Python.

## Cómo usarlo

Necesitas Python 3 y OpenCV instalado:

```bash
pip install opencv-python
python cara_camara.py
```

Se abre una ventana con el video de tu cámara y un rectángulo azul alrededor de cada rostro detectado. Para salir, pulsa la tecla `Esc`.

## Cómo funciona

- Abre la cámara con `cv2.VideoCapture(0)`.
- Convierte cada frame a escala de grises.
- Detecta rostros con el clasificador Haar `haarcascade_frontalface_default.xml`.
- Dibuja un rectángulo azul alrededor de cada rostro.
- Libera la cámara al salir.

## Qué incluye

- `cara_camara.py` — El script de detección.
- `haarcascade_frontalface_default.xml` — Clasificador Haar de rostros frontales de OpenCV.
- `portada-detect-faces.webp` — Imagen de portada de este README.

## Licencia

Pendiente de definir. Si quieres que este proyecto sea de uso libre, agrega un archivo `LICENSE` (por ejemplo MIT).
