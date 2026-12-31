# 🤖 Qwen4-35B-A3B: рабочий локальный агент на 6 ГБ GTX 1660 Super

![100% локально](https://img.shields.io/badge/100%25_local-35B_MoE-6d28d9)
![gen](https://img.shields.io/badge/gen_47.6_tok_s-brightgreen)
![ctx](https://img.shields.io/badge/context_100K-100K_ctx-blue)
![vram](https://img.shields.io/badge/6GB_VRAM-orange)
![dev20](https://img.shields.io/badge/dev20_17%2F18-blue)

[English](README.md) | Русский (README.ru.md)

35B MoE-модель (3B активных параметров) работает как настоящий рабочий агент на обычном ПК с 6 ГБ видеопамяти - не демо. Все цифры ниже - из реальных логов бенчмарков на этой машине; ничего не округлено в свою сторону.

## 🖥 Железо

| Компонент | Значение |
|---|---|
| Видеокарта | NVIDIA GTX 1660 Super, 6 ГБ VRAM (разгон: GDDR6 7500 МГц +500, ядро 1860 МГц, PL 138/138 Вт) |
| Процессор | AMD Ryzen 5 7500F |
| ОЗУ | 32 ГБ DDR5-6200 |
| ОС | Windows |
| Рабочая модель | Qwen4-35B-A3B **SC117 Abliterated UD-IQ3_S** (Unsloth Dynamic v3.5) + `ru-fix.gguf` + `hermes-adapted-lora-F16` (~18,5 ГБ на диске) |

В 6 ГБ VRAM модель не влезает: движок держит на GPU горячие слои экспертов и KV-кэш, а остальное гоняет через системную ОЗУ - поэтому всё и работает.

## ⚙️ Движок и ключевые настройки

- Движок: RustingStrata 1.8.9 (сборка CUDA, `zen4-cuda`), загрузка ~6 с
- KV-кэш: `--kv turbo4-3` (квантованный, смешанный)
- `--chunk dynamic`: адаптивный размер чанка префилла, MTP 2
- Контекст: 114688 токенов (агент сам сжимает до 100K)
- BIOS: tREFI 32768, FCLK 2133, UCLK 1:1 (настройка памяти подтверждена ZenTimings)

```
движок: rustingstrata-1.8.9-zen4-cuda
модель:  qwen4-35b-a3b-sc117-ud-iq3_s-ru-hermes
флаги:   --kv turbo4-3 --chunk dynamic --ctx 114688
```

Профиль чемпиона по скорости (предыдущая рабочая модель, в архиве):

```
движок: rustingstrata-1.8.9-zen4-cuda
модель:  qwen4-35b-a3b-unbound-iq4-xs
флаги:   --kv turbo3-2
# генерация 71,6 ток/с, префилл 525,3/510,4/489,3/472,1 (28.12)
# абсолютный пик 72,8 ток/с был на BIOS + --tail-skip 4 --chunk dynamic
```

## 🧩 LoRA

- Рабочая SC117 UD-IQ3_S: `ru-fix.gguf` + `hermes-adapted-lora-F16` (победитель A/B `UD4-RU-Heretic-Hermes` 16/18)
- Unbound IQ4_XS: чистая база, без LoRA
- Склейка QUASAR + Heretic: минус 20-35% скорости, отброшена

## 🔧 Шаги тюнинга (27-28.12)

- BIOS: UCLK=MEMCLK 1:1 (3100 МГц), FCLK 2067 -> 2133, tREFI 32768, VSOC 1,1863, Above 4G + ReBAR: GEN 48,3 -> 57,7 (+19,5%)
- BIOS + `--tail-skip 4 --chunk dynamic`: 54,5 -> 72,8 ток/с (+34%) - абсолютный пик
- Разгон GPU: GDDR6 7500 МГц (+500), PL 138/138 Вт
- Драйвер NVIDIA 621.47

## 📊 Текущая рабочая модель - замеры (30.12, чистый фон)

![Скорость текущей модели](graph2.png)

| Метрика | Значение |
|---|---|
| Генерация | **47,6 ток/с** |
| Префилл 15K | 498,6 ток/с |
| Префилл 40K | 485,7 ток/с |
| Префилл 85K | 465,9 ток/с |
| Набор качества dev20 | **17/18 OK** (94,4%) |
| Полный прогон owner50 | **43/49 OK** (87,8%), 3,7 мин/задачу |
| real4 | 3/4 OK |

## 🕰 Первый замер Qwen4 (12.12)

Первый прогон Qwen4-35B-A3B на этой машине (тред в X: [shhuzen/status/2131752820634427451](https://x.com/shhuzen/status/2131752820634427451)):

- Модель: SC117 Abliterated UD-IQ4_XS, RustingStrata 1.8.2 CUDA, эксперты на CPU (`n-cpu-moe 39`), ctx 100K, KV q4, chunk 4096
- **MTP 2: ген 49,1 ток/с, чтение 547 / 398 / 247 / 248 на 15K / 40K / 85K / 98K, needle recall 3/3 на всех глубинах**
- Уроки: автокалибровка выбрала MTP off (29,7 ток/с) - ручной MTP 2 дал +65%; движок молча срезал prefill chunk 4096 -> 1024 при нехватке VRAM (чтение 240) - вернуло KV q4
- Из комментариев трета: 39 из 40 слоёв MoE живут в DDR5, потолок задаёт ОЗУ (на DDR4 было бы заметно медленнее). На Qwen3.6-35B-A3B один только андервольт GPU (900 мВ, 1875 МГц, mem +500) поднял декод 53 -> 73

## 🏆 Почему мы остановились на SC117 UD-IQ3_S-RU-Hermes

- На том же профиле движка (`--kv turbo4-3`, чистая память): **17/18 против 12/18** у чистой Unbound IQ4_XS - заметно меньше провалов на агентских задачах
- Лучший полный прогон owner50 на этом ПК: 43/49 OK, 3,7 мин/задачу, утечек памяти 0
- Без цензуры (Abliterated) + русский LoRA-фикс: никаких отказов 5/8 как у QUASAR-QAT
- Рекорд скорости остался за предыдущей рабочей моделью Unbound IQ4_XS на `--kv turbo3-2 --tail-skip 4`: 71,6 ток/с генерация, 525,3/510,4/489,3/472,1 префилл, отказов 0/8, dev20 18/18 (28.12). Мы оставили её в архиве как чемпиона по скорости, а перешли на SC117, потому что она надёжнее как агент.

## 🐌 Что не дало прироста

- Vulkan-сборка: генерация падает на 26-41% на этой карте
- Движок v1.9.x: хуже 1.8.9 на этой карте (GitHub issue #656), прироста над 1.8.9 на длинном контексте нет
- Склейка моделей (QUASAR + Heretic): минус 20-35% скорости
- Плотные 30B (Puli 1.5 Q4_K_M): на 6 ГБ мертвы - 3,8 ток/с
- 95B MoE (NemoChonk Nano): 19,8 ток/с, в 3-5 раз медленнее 35B здесь

## ⚖️ Сравнения на том же железе

![Сравнение моделей и конфигов](graph.png)

| Модель | Генерация | Префилл 15K | Примечание |
|---|---|---|---|
| **SC117 UD-IQ3_S-RU-Hermes (текущая рабочая)** | 47,6 | 498,6 | 17/18 dev20, 43/49 owner50, без цензуры + RU |
| Unbound IQ4_XS (рекорд скорости, 28.12) | 71,6 | 525,3 | turbo3-2 + tail-skip 4, 18/18 dev20 |
| QUASAR-QAT Q4_K_M | 74,4 | 495,1 | быстрее, но цензура: 5/8 отказов |
| SC117 UD-Q4_K_XL (старый квант) | 63,9 | 480,9 | без цензуры, оставляет 1,6 ГБ ОЗУ |
| NemoChonk-95B IQ2_XXS | 19,8 | 71,9 | велика для 6 ГБ и 32 ГБ ОЗУ |
| Форк llama.cpp (llama-sudoingx) | 38,1 | 305,0 | часть операций ушла на CPU |

## 📦 Источники на Hugging Face

- SC117 Abliterated UD (база рабочей модели): [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF)
- Unbound IQ4_XS (рекорд скорости): [bartowski/nokeepai_Qwen4-35B-A3B-Unbound-GGUF](https://huggingface.co/bartowski/nokeepai_Qwen4-35B-A3B-Unbound-GGUF)
- Russian-Fix LoRA: [atrezonator/Qwen4-35B-A3B-Russian-Fix-LoRA](https://huggingface.co/atrezonator/Qwen4-35B-A3B-Russian-Fix-LoRA)
- hermes-adapted-lora-F16: [harness-hub/Qwen4-35B-A3B-hermes-adapted-xhigh-preview](https://huggingface.co/harness-hub/Qwen4-35B-A3B-hermes-adapted-xhigh-preview)
- NemoChonk-95B (тестировалась, велика): [AtomicChat/NemoChonk-Nano-95B-A7B-Uncensored-GGUF](https://huggingface.co/AtomicChat/NemoChonk-Nano-95B-A7B-Uncensored-GGUF)
- langleak-fix LoRA (тестировалась): [Baguvics/Qwen4-35B-A3B-langleak-fix-LoRA](https://huggingface.co/Baguvics/Qwen4-35B-A3B-langleak-fix-LoRA)
- QUASAR-QAT Q4_K_M (в таблице сравнения): [QUASAR-QAT/Qwen4-35B-A3B-GGUF](https://huggingface.co/QUASAR-QAT/Qwen4-35B-A3B-GGUF)
- Puli 1.5 30B Q4_K_M (dense 30B, отсеяна): [LoyalAI/Loyal-Puli-1.5-30B-GGUF](https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B-GGUF)
- Форк llama.cpp под RTX 3060 (тестировался, хуже на нашем железе): [sudoingX/llama.cpp](https://github.com/sudoingX/llama.cpp), ветка `qwen4-rtx3060`

## ✍️ Честная подпись

Этот репозиторий, оба README и пост в X полностью подготовила сама локальная модель Qwen4-35B-A3B на этом самом ПК, по своим же логам бенчмарков. Облачные сервисы для текста не использовались.

### Мой сетап и инструменты

- Модель: Qwen4-35B-A3B SC117 UD-IQ3_S-RU-Hermes, локально
- Движок: RustingStrata 1.8.9, сборка CUDA
- Флаги: `--kv turbo4-3 --chunk dynamic --ctx 114688`
- Агентские инструменты при подготовке: терминал, чтение/запись/поиск файлов, веб-поиск, автоматизация браузера в Chrome владельца, локальная память, планировщик задач