# Fallback Mirror — TinyASR Models for likeMax

Эта папка — единственный источник загрузки моделей для офлайн-расшифровки голосовых сообщений и живой диктовки в **likeMax**.

## Зачем это нужно

`likeMax` скачивает модели **только** из этой папки в репозитории `infikot/like-max` с жёсткой проверкой SHA-256 (и при загрузке до сохранения на диск, и перед загрузкой в нативный движок `libtinyasr.so`). Прямая загрузка с HuggingFace отключена, чтобы обновления апстрима не ломали закреплённые хеши и не позволяли подменить файл.

Модели **не вшиваются в APK** и **не докачиваются автоматически в фоне** — загрузка запускается только пользователем в настройках `likeMax → Экспериментальные → Расшифровка голосовых`.

## Содержимое и контрольные суммы (SHA-256)

| Файл | Назначение | Размер (`.gz`) | SHA-256 (`.gz`) | Размер (распак.) | SHA-256 (распакованный файл, проверяется `likeMax`) |
|---|---|---|---|---|---|
| `en-ru-uk.tzf.gz` | Основная INT4 ASR-модель (ru / en / uk) | 33 400 935 Б (~31.9 МБ) | `5215d4e6c90b9c119f1267862d83833ba5b6ea9c28c5df4ebefe4265e26f2f53` | 38 257 705 Б (~36.5 МБ) | `78ab8bfdf294829dcc804ec9403283bb9ce4e69483ea59812c49ea5934b7ee69` |
| `silero_vad.onnx.gz` | Silero VAD (детектор речи) | 1 936 861 Б (~1.85 МБ) | `4f4fd094f7d05a852d037c5c190c91fd2c0b87047f4f788da63ad7322e7fbc13` | 2 204 103 Б (~2.10 МБ) | `f6f4407b41e05e277e7f5cfd9b9ae957b1dfe763c6076a934734c0b448e09b31` |
| `tinylid.bin.gz` | TinyLID (автоопределение языка для режима `auto`) | 3 877 996 Б (~3.70 МБ) | `40237963d6012b31ac8a62a3efe887f0a1a1a07ed6dd99bf0b3e48b739029876` | 4 443 098 Б (~4.24 МБ) | `fd4535843d26625a3267b5ca269e145007c62188da718672930bb409653e64bc` |

## Прямые ссылки (raw)

- `https://raw.githubusercontent.com/infikot/like-max/main/Fallback%20Mirror/en-ru-uk.tzf.gz`
- `https://raw.githubusercontent.com/infikot/like-max/main/Fallback%20Mirror/silero_vad.onnx.gz`
- `https://raw.githubusercontent.com/infikot/like-max/main/Fallback%20Mirror/tinylid.bin.gz`

Исходные файлы взяты без изменений из `TelegramMessenger/TinyASR` (`https://huggingface.co/TelegramMessenger/TinyASR/tree/main/models`).