<div align="center">

# 🎙 Echo

**Локальная транскрипция аудио с разделением на спикеров**

[![Platform](https://img.shields.io/badge/platform-macOS%2014%2B-lightgrey?logo=apple)](https://www.apple.com/macos/)
[![Swift](https://img.shields.io/badge/swift-5.10%2B-orange?logo=swift)](https://swift.org)
[![Architecture](https://img.shields.io/badge/arch-Apple%20Silicon-blue?logo=apple)](https://www.apple.com/mac/m1/)
[![License](https://img.shields.io/badge/license-Apache%202.0-green)](LICENSE)
[![Status](https://img.shields.io/badge/status-In%20Development-yellow)]()

*Echo — нимфа из греческой мифологии, которая могла лишь повторять чужие слова.*
*Идеальная метафора для транскрипции.*

</div>

---

## Что это

Echo — нативное macOS-приложение для **автоматической транскрипции** аудио и видео с **диаризацией спикеров** (определение кто и когда говорил). Работает **полностью офлайн** на Apple Silicon, без отправки данных в облако.

- 🔒 **Приватность**: данные не покидают устройство
- ⚡ **Скорость**: 1 минута аудио за ~3 секунды на M2
- 🌍 **25 языков**: включая русский
- 👥 **Диаризация**: автоматическое разделение по спикерам
- 📤 **Экспорт**: TXT, DOCX, SRT, VTT, JSON, Markdown

---

## Требования

| Параметр | Значение |
|---|---|
| ОС | macOS 14.0 Sonoma и новее |
| Архитектура | Apple Silicon (M1, M2, M3, M4+) |
| Место на диске | ~2 GB (для моделей) |
| RAM | 4 GB минимум, 8 GB рекомендуется |

> ⚠️ Приложение **не работает** на Intel Mac — требуется Apple Neural Engine.

---

## Технологический стек

| Компонент | Технология | Назначение |
|---|---|---|
| Язык | Swift 5.10+ | Нативная разработка |
| UI | SwiftUI | Интерфейс |
| Транскрипция | WhisperKit | Речь → текст |
| Диаризация | NativeDiarizer и SpeakerAligner | Разделение спикеров |
| ML Runtime | CoreML + Apple Neural Engine | On-device inference |
| Аудио | AVFoundation | Загрузка и конвертация |
| Сохранение | ExportService | Экспорт результата |
| Архитектура | MVVM + Coordinator | Структура кода |

---

## Архитектура

Устройство, границы и сценарии отказа описаны в [arc42](docs/architecture/arc42.md).
Порядок вызовов задаёт [модель экрана расшифровки](Echo/Features/Transcription/TranscriptionViewModel.swift).

1. AudioConverter готовит отсчёты аудио.
2. WhisperTranscriptionService загружает модель WhisperKit и распознаёт речь с интервалами слов.
3. NativeDiarizer выделяет группы говорящих. SpeakerAligner связывает их со словами.
4. Экран показывает результат, который можно сохранить через диалог экспорта.

Службы TranscriptionService и DiarizationService оставлены в проекте как отдельный вариант. Следующие примеры относятся к нему.

## Ключевые API (FluidAudio)

```swift
// Транскрипция
let transcriber = TranscriberManager()
try await transcriber.prepareModels()
let result = try await transcriber.transcribe(audioPath: url)
// result.segments: [Segment] с word-level timestamps

// Диаризация
let diarizer = OfflineDiarizerManager()
try await diarizer.prepareModels()
let segments = try await diarizer.process(audio: samples)
// segments: [(speaker: String, start: Double, end: Double)]
```

---

## Поддерживаемые форматы

**Входные форматы:**
- Аудио: `.mp3` `.m4a` `.wav` `.aac` `.ogg` `.flac` `.opus`
- Видео: `.mp4` `.mov` `.m4v` `.mkv` (извлекается аудиодорожка)

**Экспорт:**

| Формат | Описание | Спикеры |
|---|---|---|
| `.txt` | Простой текст с именами и таймстемпами | ✅ |
| `.docx` | Word с форматированием по спикерам | ✅ |
| `.srt` | Субтитры для видео | ✅ |
| `.vtt` | WebVTT для веб | ✅ |
| `.json` | Полная структура с метаданными | ✅ |
| `.md` | Markdown с заголовками по спикерам | ✅ |

---

## Сборка и запуск

```bash
# Клонировать репозиторий
git clone https://github.com/vladimiraldushin/echo-app.git
cd echo-app

# Открыть в Xcode
open Echo.xcodeproj

# Зависимости (SPM, подтянутся автоматически):
# - FluidAudio: https://github.com/FluidInference/FluidAudio

# Собрать: ⌘B в Xcode
# Запустить: ⌘R в Xcode
```

**Первый запуск** автоматически скачает ML-модели (~1.5 GB):
- Parakeet TDT v3 (транскрипция) — Apache 2.0
- Pyannote (диаризация) — CC BY 4.0 ⚠️ требует согласия пользователя

---

## Целевые показатели производительности

| Операция | Цель | Условия |
|---|---|---|
| Транскрипция | RTF ≤ 0.05x | 1 мин аудио за 3 сек на M2 |
| Диаризация | RTF ≤ 0.03x | 1 мин аудио за 2 сек |
| Запуск | < 3 сек | Модели уже загружены |
| Точность (WER) | ≤ 15% | Чистое аудио |
| Диаризация (DER) | ≤ 20% | 2–4 спикера |
| RAM | < 1.5 GB | При обработке 1 ч аудио |

---

## Этапы разработки

### ✅ Этап 0 — Инициализация (завершён)
- [x] Репозиторий создан
- [x] Страница проекта в Notion Knowledge Base
- [x] ТЗ задокументировано

### 🔄 Этап 1 — Базовая транскрипция (2–3 недели)
- [ ] Настройка Xcode-проекта, MVVM + Coordinator
- [ ] Подключение FluidAudio через SPM
- [ ] `AudioConverter`: AVFoundation → 16kHz mono Float32 PCM
- [ ] `TranscriptionService`: Parakeet TDT v3
- [ ] Базовый UI: Drag & Drop, прогрессбар, результат
- [ ] Экспорт в `.txt`
- **Критерий:** 10 мин русского аудио → транскрипция ≤ 60 сек на M1

### ⬜ Этап 2 — Диаризация (2–3 недели)
- [ ] `DiarizationService`: OfflineDiarizerManager
- [ ] `AlignmentService`: сопоставление по таймстемпам
- [ ] UI: цветовая разметка спикеров
- [ ] Переименование спикеров + ручное исправление
- [ ] Экспорт `.txt` и `.json` с разметкой
- **Критерий:** 2–4 спикера разделяются с точностью ≥ 85%

### ⬜ Этап 3 — Полный продукт (2 недели)
- [ ] История транскрипций (SwiftData)
- [ ] Встроенный аудиоплеер с синхронизацией по тексту
- [ ] Поиск по тексту транскрипции
- [ ] Полный набор экспорта: `.docx`, `.srt`, `.vtt`, `.md`
- [ ] Пакетная обработка нескольких файлов
- [ ] Настройки: язык, папка экспорта, число спикеров
- [ ] Локализация RU / EN
- [ ] Онбординг (скачивание моделей при первом запуске)
- **Критерий:** 30 мин аудио → транскрипция < 3 мин на M2, 0 крэшей

---

## Workflow разработки

> Правила для каждого значимого изменения:

1. **`git push`** — запушить изменения в GitHub
2. **Changelog в Notion** — добавить запись сверху со ссылкой на коммит/PR
3. **Трекер проектов** — обновить «Следующий шаг»
4. **Статус** — обновить если фаза изменилась

**Формат коммитов:**
```
feat: описание новой функциональности (Этап N)
fix: описание исправления
refactor: описание рефакторинга
docs: обновление документации
test: добавление тестов
```

**Notion-ссылки:**
- [Страница проекта](https://www.notion.so/315252c23cda815ab6bdd4c098fe460a)
- [Changelog](https://www.notion.so/315252c23cda81989f67d586810d0fc3)
- [ТЗ](https://www.notion.so/315252c23cda819091dee638e7c8daab)

---

## Тестирование

```bash
# Unit-тесты
xcodebuild test -scheme Echo -destination 'platform=macOS'
```

**Тестовые сценарии:**
1. Монолог RU, 5 мин — базовая транскрипция
2. Диалог 2 спикеров RU, 15 мин — диаризация
3. Совещание 3–5 спикеров, 60 мин — нагрузочный тест
4. Аудио с фоновым шумом — устойчивость к шуму
5. Файл с паузами — корректность пауз

**Приёмочные критерии MVP:**
- 0 крэшей на 20 тестовых файлах
- WER ≤ 15% (Word Error Rate)
- DER ≤ 20% (Diarization Error Rate, 2–4 спикера)
- 100% открываемость экспортных файлов в целевых приложениях

---

## Зависимости и лицензии

| Пакет | Репозиторий | Лицензия |
|---|---|---|
| FluidAudio | [FluidInference/FluidAudio](https://github.com/FluidInference/FluidAudio) | Apache 2.0 |
| Parakeet TDT v3 | Через FluidAudio SDK | Apache 2.0 |
| Pyannote models | [huggingface.co/FluidInference](https://huggingface.co/FluidInference) | CC BY 4.0 |

> **Важно:** Pyannote-модели (CC BY 4.0) требуют согласия пользователя при первом запуске при коммерческом использовании.

---

## Открытые вопросы

- [ ] Real-time транскрипция с микрофона? (отдельный спринт)
- [ ] Публикация в Mac App Store? (влияет на Sandbox-ограничения)
- [ ] Интеграция с Notion / Google Docs для экспорта?
- [ ] Speaker ID — идентификация конкретных людей, не только разделение?

---

## Лицензия

[Apache License 2.0](LICENSE)

---

<div align="center">
<sub>Echo App · 2026 · Локальная транскрипция для тех, кто ценит приватность</sub>
</div>
