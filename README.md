<p align="center"><img src="logo.png" width="140" alt="Logo de Yori AI"></p>

# Yori AI: asistente de IA local y gratis para Windows, en español

Yori AI es una inteligencia artificial que funciona en tu propia PC. Conversa, trabaja con tus documentos, crea imágenes y habla, sin suscripción. También puedes usarla desde tu celular Android.

### [⬇️ Descargar Yori AI para Windows y Android](https://github.com/proyecto-sukunai/yori/releases/latest)

![Yori AI respondiendo en el chat](yori_chat.jpg)

![Imagen original creada con Yori AI en la propia PC](yori_imagen.jpg)

*Imagen original creada con Yori en la propia PC, con el modelo DreamShaper 8 LCM.*

## Qué puede hacer

- **Chat con IA en tu PC:** usa modelos GGUF con llama.cpp, y tus conversaciones se guardan en tu computadora.
- **Documentos:** pregúntale por el contenido de tus archivos.
- **Imágenes:** créalas en tu propia PC con Stable Diffusion.
- **Voz:** escucha sus respuestas.
- **Celular:** conecta la aplicación Android con tu PC mediante un código QR.

## Qué descargar

| Archivo | Para qué sirve |
|---|---|
| `Yori_AI_Instalador` | La opción más fácil. Incluye la creación de imágenes. |
| `Yori_AI_portable` | Se usa sin instalar: descomprime y abre `Yori_AI_Portable.exe`. |
| `Yori_AI_motor_imagenes` | Opcional: añade la creación de imágenes a la versión portable. |
| `Yori_Android.apk` | Para usar desde el celular la Yori de tu PC. |

## Requisitos

- Windows 10 u 11 de 64 bits.
- 16 GB de RAM recomendados.
- Unos 5 GB libres, más el espacio de los modelos.
- La tarjeta gráfica es opcional. Con NVIDIA va más rápido; AMD e Intel se activan en Ajustes (Vulkan).

## Cómo empezar

1. Descarga el instalador y ábrelo.
2. Windows puede avisar de que el programa no está firmado: «Más información → Ejecutar de todas formas».
3. Descarga un modelo desde la propia Yori y escribe tu primer mensaje.
4. Para el celular: **Ajustes → Emparejar App Android**. Ambos deben estar en la misma red o en una VPN como Tailscale.

No abras el puerto 5000 en tu módem ni compartas el código QR: quien lo tenga puede usar tu Yori.

## Dónde se desarrolló

Yori se desarrolla y se prueba en esta PC. Es solo un dato informativo: **no son las especificaciones recomendadas ni las mínimas**. Lo que necesitas está en «Requisitos».

| Componente | Modelo |
|---|---|
| Procesador | Intel Xeon W-2155 (10 núcleos) |
| Memoria | 16 GB de RAM DDR4 |
| Tarjetas gráficas | NVIDIA Quadro P2000 (5 GB) y Quadro P1000 (4 GB) |
| Sistema | Windows 10 Pro for Workstations |

## Preguntas frecuentes

**¿Funciona sin internet?** Sí, una vez descargado el modelo. Necesitan internet las búsquedas web y las descargas.

**¿Es gratis?** Sí. Es gratuita, pero no es de código abierto. Consulta la [licencia](LICENCIA.txt), la [privacidad](PRIVACIDAD.txt) y los [componentes de terceros](TERCEROS.txt).

**¿Mi PC tiene poca memoria?** Prueba [Shiori AI](https://github.com/proyecto-sukunai/shiori), pensada para laptops con 8 GB de RAM.

---

**In English:** Yori AI is a free, local AI assistant for Windows with an Android companion app. It runs GGUF models on your own PC for chat, documents, images and voice. The interface is in Spanish.

Yori AI es parte de **Proyecto Sukunai**.
