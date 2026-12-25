# Fallback Mirror — TinyASR Models for likeMax

Эта папка используется как резервное зеркало (fallback) для офлайн-расшифровки голосовых сообщений и живой диктовки в **likeMax**.

## Зачем это нужно

По умолчанию `likeMax` скачивает модели напрямую из официального репозитория Telegram на HuggingFace:

- `https://huggingface.co/TelegramMessenger/TinyASR/tree/main/models`

Если HuggingFace недоступен, заблокирован или отвечает с ошибкой, `likeMax` автоматически переключается на эту папку (`Fallback Mirror`) в репозитории `infikot/like-max`.

Модели **не вшиваются в APK** и **не докачиваются автоматически в фоне** — загрузка запускается только пользователем в настройках `likeMax → Экспериментальные → Расшифровка голосовых`.

## Содержимое

| Файл | Назначение | Размер (`.gz`) |
|---|---|---|
| `en-ru-uk.tzf.gz` | Основная INT4 ASR-модель (русский / английский / украинский) | 33 400 935 байт (~31.9 МБ) |
| `silero_vad.onnx.gz` | Silero VAD (детектор речи) | 1 936 861 байт (~1.85 МБ) |
| `tinylid.bin.gz` | TinyLID (автоопределение языка для режима `auto`) | 3 877 996 байт (~3.70 МБ) |

## Прямые ссылки (raw)

- `https://raw.githubusercontent.com/infikot/like-max/main/Fallback%20Mirror/en-ru-uk.tzf.gz`
- `https://raw.githubusercontent.com/infikot/like-max/main/Fallback%20Mirror/silero_vad.onnx.gz`
- `https://raw.githubusercontent.com/infikot/like-max/main/Fallback%20Mirror/tinylid.bin.gz`

Исходные файлы взяты без изменений из `TelegramMessenger/TinyASR`.
