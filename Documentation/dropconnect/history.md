# История и полное сравнение исходников XanMod

[README](../../README.md) · [Измерения](measurements.md)

## Точные точки отсчёта

| Тег | Исходный коммит | Роль |
|---|---|---|
| [7.3.7-xanmod1](https://gitlab.com/xanmod/linux/-/tags/7.3.7-xanmod1) | `31976b6e8f801060078d0a9f2cb2e1ce3a4e37c0` | Версия ядра основной ветки. Upstream tree `453e9545e605d923634fc125152825d6638dde8e`. |
| [7.2.12-xanmod1](https://gitlab.com/xanmod/linux/-/tags/7.2.12-xanmod1) | `20e157f3c2ae` | Точная база профильных и virtio-испытаний. |
| [6.18.66-xanmod1](https://gitlab.com/xanmod/linux/-/tags/6.18.66-xanmod1) | `593c3a09faa2b7a4644f49e88b54810cb7f84b9f` | Точная база теста TCP Collapse. |

В основной ветке к ядру 7.3.7 добавлены документация и четыре файла профиля 7.2.12. Изменения исполняемого кода сохранены на исследовательских ветках. Два варианта virtio применяются по отдельности. Исторический LTS tracepoint сравнивается только со своей исходной сборкой.

```mermaid
flowchart LR
  M["XanMod 7.3.7"] --> Main["main · исходники, профиль, README"]
  B["XanMod 7.2.12"] --> P["Профиль гостя"]
  P --> S["Одиночный split-дескриптор"]
  P --> I["Короткое освобождение split"]
  L["XanMod 6.18.66"] --> K["Диагностика TCP Collapse"]
```

## Индекс проектных изменений

Даты ниже — исходные даты авторов с часовым поясом Git. В публичной версии контактные данные и описания профиля обезличены. Поэтому у части публичных коммитов другой ID, а порядок изменения кода и исходные даты сохранены.

| Исходный commit | Дата автора | Ветка и изменение |
|---|---|---|
| `abc049c117ed` | 2026-12-02 22:06:23 +03:00 | Добавлены базовый конфиг гостя и справка. |
| `3aa200ad4657` | 2026-12-03 02:01:07 +03:00 | Записан проверяемый профиль CPU16 с отключением MAXSMP. |
| `edd7b91c17cd` | 2026-12-03 04:25:18 +03:00 | Добавлен отдельный фрагмент для сборки без IIO. |
| `385eee98675b` | 2026-12-03 07:34:55 +03:00 | Зафиксированы параметры локальной сборки и применения фрагментов. |
| `eccef80d960a` | 2026-12-03 07:47:09 +03:00 | `research/virtio-single` — узкое освобождение одиночного split-дескриптора. |
| `d69d5c438114` | 2026-12-03 08:13:53 +03:00 | `research/virtio-inline` — альтернативный короткий обработчик. |
| `40693a5e1aaa` | 2026-12-04 11:00:29 +03:00 | `research/tcp-collapse-lts` — диагностика уплотнения очереди приёма TCP. |

| Область | Файлы |
|---|---|
| Общий профиль | `CONFIGS/x86_64/config-bridge`, `CONFIGS/x86_64/README-bridge.md`, `CONFIGS/x86_64/bridge-cpu16.fragment`, `CONFIGS/x86_64/bridge-noiio.fragment` |
| Оба независимых virtio-патча | `drivers/virtio/virtio_ring.c` |
| Диагностика LTS | `include/trace/events/tcp.h` и `net/ipv4/tcp_input.c` |

```sh
git diff 7.3.7-xanmod1 main --stat
git diff 7.2.12-xanmod1 research/virtio-single --stat
git diff 7.2.12-xanmod1 research/virtio-inline --stat
git diff 6.18.66-xanmod1 research/tcp-collapse-lts --stat
git log --format='%h %aI %cI %s' 7.2.12-xanmod1..research/virtio-single
git log --format='%h %aI %cI %s' 7.2.12-xanmod1..research/virtio-inline
git log --format='%h %aI %cI %s' 6.18.66-xanmod1..research/tcp-collapse-lts
```

## Публичные ссылки на исследовательские коммиты

| Исходный SHA | Публичный commit GitHub |
|---|---|
| `abc049c117ed` | [`3f41d46addff`](https://github.com/MrFaDeveloper/XanMod/commit/3f41d46addff112faa2bed82b0c5e03168370d10) |
| `3aa200ad4657` | [`ba344b8603d0`](https://github.com/MrFaDeveloper/XanMod/commit/ba344b8603d0f03bc23b692627d82a7fc5426e08) |
| `edd7b91c17cd` | [`f3e5f41c98da`](https://github.com/MrFaDeveloper/XanMod/commit/f3e5f41c98da0e28bbc6058cd90e6f799dc10815) |
| `385eee98675b` | [`4c5cc792da2b`](https://github.com/MrFaDeveloper/XanMod/commit/4c5cc792da2b299b88cca051456e2b6b5bf301a1) |
| `eccef80d960a` | [`7fbb4b23b540`](https://github.com/MrFaDeveloper/XanMod/commit/7fbb4b23b540d3cbe60540f275f8353aa8f2f000) |
| `d69d5c438114` | [`d8195a1ef8d3`](https://github.com/MrFaDeveloper/XanMod/commit/d8195a1ef8d3182061048816ab87306ddd2e2831) |
| `40693a5e1aaa` | [`4e766b68d5f5`](https://github.com/MrFaDeveloper/XanMod/commit/4e766b68d5f5013a29c1333e9ba4650a575a5ea3) |
