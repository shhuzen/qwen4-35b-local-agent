# 🤖 Qwen4-35B-A3B: рабочий локальный агент на 6 ГБ GTX 1660 Super

![100% локально](https://img.shields.io/badge/100%25_local-35B_MoE-6d28d9)
![gen](https://img.shields.io/badge/gen_61.2_tok_s-brightgreen)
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
| ОЗУ | 32 ГБ DDR5-6200 (Patriot) |
| ОС | Windows |
| Рабочая модель | Qwen4-35B-A3B **SC117 Abliterated UD-IQ3_S** (Unsloth Dynamic v3.5) + `ru-fix.gguf` + `hermes-adapted-lora-F16` (~18,5 ГБ на диске) |

В 6 ГБ VRAM модель не влезает: движок держит на GPU горячие слои экспертов и KV-кэш, а остальное гоняет через системную ОЗУ - поэтому всё и работает.

## ⚙️ Движок и ключевые настройки

- Движок: RustingStrata **1.9.4** (сборка CUDA, `zen4-cuda`), QSA fast-attention включён через env, загрузка ~5 с
- KV-кэш: `--kv q4` на GPU с `STRATA_KV_GROW_MOE=1` и `STRATA_KV_HOST=all` - контекст 98K влезает и держится
- `--chunk dynamic --tail-skip 4`, MTP 3 (`draftMax 3`), batch/ubatch 4096 (выбрано префилл-миктестами)
- Контекст: 114688 токенов

```
движок: rustingstrata-1.9.4-zen4-cuda + QSA env
модель:  qwen4-35b-a3b-sc117-ud-iq3_s-ru-hermes
флаги:   --kv q4 --chunk dynamic --tail-skip 4 --draft-max 3 --ctx 114688
env:     STRATA_QSA=1 STRATA_QSA_MODE=1 STRATA_QSA_KV=1 STRATA_QSA_MTP=1
         STRATA_QSA_MOE=1 --QSA-DECODE-OP=1 STRATA_KV_GROW_MOE=1 STRATA_KV_HOST=all
```

Профиль рекорда скорости (та же модель, `--kv turbo4-3 --tail-skip 4`, draftMax 3): **69,9 ток/с** генерация, префилл 490,6/418,1 на 15K/40K - но декод 98K падает, поэтому рабочий профиль держит `--kv q4` + `STRATA_KV_HOST=all`.

## 🧩 LoRA

- Рабочая SC117 UD-IQ3_S: `ru-fix.gguf` + `hermes-adapted-lora-F16` (победитель A/B `UD4-RU-Heretic-Hermes` 16/18)
- Unbound IQ4_XS: чистая база, без LoRA
- Склейка QUASAR + Heretic: минус 20-35% скорости, отброшена

## 🔧 Шаги тюнинга

27-28.12:

- BIOS: UCLK=MEMCLK 1:1 (3100 МГц), FCLK 2067 -> 2133, tREFI 32768, VSOC 1,1863, Above 4G + ReBAR: GEN 48,3 -> 57,7 (+19,5%)
- BIOS + `--tail-skip 4 --chunk dynamic`: 54,5 -> 72,8 ток/с (+34%) - абсолютный пик
- Разгон GPU: GDDR6 7500 МГц (+500), PL 138/138 Вт
- Драйвер NVIDIA 621.47

31.12-01.01 (движок 1.9.4 + QSA):

- QSA env задан: префилл 15K 380 -> 501 ток/с (та же генерация 46)
- `--tail-skip 4` сверху: генерация 46 -> 64,3 ток/с
- `STRATA_KV_GROW_MOE=1` + `STRATA_KV_HOST=all`: контекст 98K влезает и держится (префилл 478,1 ток/с, recall 3/3, cache hit 1,4 с)
- Батч 4096 выбран префилл-миктестом (pf-b4096-q5 501,9 против b2048-q2 302,8)

## 📊 Текущая рабочая модель - замеры (31.12-01.01, чистый фон)

![Скорость текущей модели](graph2.png)

| Метрика | Значение |
|---|---|
| Генерация | **61,2 ток/с** (15K, чистый фон) |
| Префилл 15K | 527,7 ток/с |
| Префилл 40K | 462,5 ток/с |
| Префилл 98K | 478,1 ток/с |
| Needle recall (15K/40K/98K) | **3/3** |
| Cache hit на 98K | 1,4 с |
| Загрузка модели | ~5 с, VRAM 5310 МиБ |
| Набор качества dev20 | **17/18 OK** (94,4%) |
| Полный прогон owner50 | **43/49 OK** (87,8%), 3,7 мин/задачу |
| real4 | 3/4 OK |

Предыдущий рабочий профиль (30.12, движок 1.8.9, `--kv turbo4-3`): 47,6 ток/с генерация, префилл 498,6/485,7/465,9 на 15K/40K/85K. Профиль 31.12 быстрее по генерации на ~29% и держит 98K без падений.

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
- Рекорд скорости остался за архивным профилем Unbound IQ4_XS (`--kv turbo3-2 --tail-skip 4`): 71,6 ток/с генерация, 525,3/510,4/489,3/472,1 префилл, отказов 0/8, dev20 18/18 (28.12). Мы оставили её в архиве как чемпиона по скорости, а перешли на SC117, потому что она надёжнее как агент.

## 📋 Внешние лидерборды (сверка, 29.12-01.01)

- Qwen4 UD3.5 UD-IQ3_S: #18 на лидерборде локальных LLM (57,5, 0 отказов) - сходится с нашим выбором рабочей модели
- NemoChonk-95B IQ2_XXS: #5 (68,83) - на бумаге быстро, но на нашей карте 6 ГБ выходит ~20 ток/с
- Muse-Glimmer-30B UD-Q4_K_M: #7 (83,56) - плотная модель, в наш VRAM-бюджет лезет иначе

## 🐌 Что не дало прироста

- Vulkan-сборка: генерация падает на 26-41% на этой карте
- Движок 1.9.x **без** QSA env: здесь медленнее 1.8.9 (генерация 46 против 47,6, префилл 15K 380 против 498,6)
- `--kv-stream` с MTP: молча игнорируется, нулевой эффект
- `--kv turbo4-2`: вообще не стартует
- `--kv turbo3-2` на 98K: декод падает - рабочему профилю нужны `--kv q4` + `STRATA_KV_HOST=all`
- `--vram-margin 1024`: нулевой эффект
- Склейка моделей (QUASAR + Heretic): минус 20-35% скорости
- Плотные 30B (Puli 1.5 Q4_K_M): на 6 ГБ мертвы - 3,8 ток/с
- 95B MoE (NemoChonk Nano IQ2_XXS, тест на лучших флагах 01.01): 19,9 ток/с генерация, 269,3 префилл 15K - всё равно велика для 6 ГБ + 32 ГБ ОЗУ
- Agnes-3.1-Flash-101B: 18,9 ток/с генерация, 36,4 префилл - префилл валится с глубиной

## ⚖️ Сравнения на том же железе

![Сравнение моделей и конфигов](graph.png)

| Модель | Генерация | Префилл 15K | Примечание |
|---|---|---|---|
| **SC117 UD-IQ3_S-RU-Hermes (текущая рабочая, 31.12)** | 61,2 | 527,7 | 17/18 dev20, 43/49 owner50, без цензуры + RU, 98K держится |
| Та же модель, профиль рекорда скорости (31.12) | 69,9 | 490,6 | turbo4-3 + tail-skip 4, но 98K декод падает |
| Unbound IQ4_XS (архивный чемпион, 28.12) | 71,6 | 525,3 | turbo3-2 + tail-skip 4, 18/18 dev20 |
| QUASAR-QAT Q4_K_M | 74,4 | 495,1 | быстрее, но цензура: 5/8 отказов |
| SC117 UD-Q4_K_XL (старый квант) | 63,9 | 480,9 | без цензуры, оставляет 1,6 ГБ ОЗУ |
| NemoChonk-95B IQ2_XXS (лучшие флаги, 01.01) | 19,9 | 269,3 | велика для 6 ГБ + 32 ГБ ОЗУ |
| Agnes-3.1-Flash-101B (01.01) | 18,9 | 36,4 | префилл валится с глубиной |
| Форк llama.cpp (llama-sudoingx) | 38,1 | 305,0 | часть операций ушла на CPU |

## 📦 Источники на Hugging Face

- Репозиторий модели на HF (шарды + гид + LoRA): [shhuzen/Qwen4-35B-A3B-SC117-UD-IQ3_S-RU-Hermes](https://huggingface.co/shhuzen/Qwen4-35B-A3B-SC117-UD-IQ3_S-RU-Hermes)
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
- Движок: RustingStrata 1.9.4, сборка CUDA + QSA env
- Флаги: `--kv q4 --chunk dynamic --tail-skip 4 --draft-max 3 --ctx 114688`, `STRATA_KV_GROW_MOE=1 STRATA_KV_HOST=all`
- Агентские инструменты при подготовке: терминал, чтение/запись/поиск файлов, веб-поиск, автоматизация браузера в Chrome владельца, локальная память, планировщик задач