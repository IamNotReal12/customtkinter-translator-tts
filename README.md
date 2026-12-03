# 🌐 Traductor con voz

Aplicación de escritorio en Python que traduce de español a inglés y reproduce la pronunciación.

## Características

- 🔄 **Traducción en Tiempo Real:** Integración con `deep_translator` para traducir de español a inglés.
- 🔊 **Reproducción de Audio (TTS):** Generación de voz mediante `gTTS` y reproducción asíncrona mediante `pygame.mixer`.
- 🎨 **Interfaz de Usuario Limpia:** Paneles dobles con manejo de estados (`enabled`/`disabled`) y placeholders interactivos.

## Instalación

```bash
git clone https://github.com/IamNotReal12/customtkinter-translator-tts.git
cd customtkinter-translator-tts
python -m venv .venv
# Windows: .venv\Scripts\activate    Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
```

## Ejecución

```bash
python main.py
```

Necesita conexión a internet y tres imágenes en la carpeta del proyecto: `Arrow.png`, `Blue_Audio.png` y `caneca.png`. Todavía no están en el repositorio y sin ellas la aplicación no abre.

## Licencia

[MIT](LICENSE)
