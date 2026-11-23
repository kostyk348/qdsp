# Changelog

Формат: [Keep a Changelog](https://keepachangelog.com/ru/1.1.0/),
версии — [SemVer](https://semver.org/lang/ru/).

Записи собраны из `git log` между тегами; каждый пункт — ссылка на коммит.
Merge-коммиты в список не попадают.

## [Unreleased]

Изменения после тега `v0.1.0` (2026-07-14). README называет исправления ниже
версией **0.2.0**; тег `v0.2.0` пока не поставлен — он ставится только после
зелёного CI на соответствующем SHA.

### Добавлено

- Первые unit-тесты (`tests/test_qdsp.c`, 15 проверок на host, без железа):
  насыщение, умножение, `q15_abs`, биквад, one-pole, Гёрцель, огибающая, FIR,
  пик и RMS ([4ba603a](https://github.com/kostyk348/qdsp/commit/4ba603a)).
- CMake-сборка тестов и демо + `ctest` в CI
  ([4ba603a](https://github.com/kostyk348/qdsp/commit/4ba603a)).
- README: баннер и шапка в стиле CapsuleCraft, бейджи
  ([b358afc](https://github.com/kostyk348/qdsp/commit/b358afc),
  [261e627](https://github.com/kostyk348/qdsp/commit/261e627),
  [777dd52](https://github.com/kostyk348/qdsp/commit/777dd52)).

### Исправлено

- `q15_abs(-32768)` возвращал −32768 (отрицательное «абсолютное значение»);
  теперь насыщается до +1.0
  ([4ba603a](https://github.com/kostyk348/qdsp/commit/4ba603a)).
- `qdsp_rms_acc` копил сумму квадратов в `int32_t` и переполнялся уже на
  втором отсчёте полной шкалы — аккумулятор переведён на `int64_t`
  ([4ba603a](https://github.com/kostyk348/qdsp/commit/4ba603a)).
- Тесты: `#include <stdlib.h>` для `labs` (gcc с `-Werror` отвергает неявное
  объявление) ([e4a70d5](https://github.com/kostyk348/qdsp/commit/e4a70d5)).
- CI: `-lm` после объекта (порядок линковки) и явный `-std=gnu99`
  ([7a01dc3](https://github.com/kostyk348/qdsp/commit/7a01dc3)).
- README: бейджи CI случайно попали внутрь блока кода — убраны
  ([4740314](https://github.com/kostyk348/qdsp/commit/4740314)).

## [0.1.0] — 2026-07-14

Первый выпуск: header-only C99-библиотека Q15-примитивов для МК без FPU.

### Добавлено

- `qdsp_biquad_t` (биквад, Direct Form II Transposed), `qdsp_onepole_t`,
  `qdsp_goertzel_t`, `qdsp_envelope_t`, `qdsp_fir_t`, пик и блочный RMS —
  всё `static inline`, без глобального состояния и динамической памяти
  ([0122e32](https://github.com/kostyk348/qdsp/commit/0122e32)).
- Генераторы коэффициентов `tools/gen_biquad.py` и `tools/gen_goertzel.py`,
  демо `examples/demo.c` и float-эталон `examples/reference.py`
  ([0122e32](https://github.com/kostyk348/qdsp/commit/0122e32)).
- CI: компиляция и прогон демо, float-эталон, генераторы коэффициентов
  ([2827eff](https://github.com/kostyk348/qdsp/commit/2827eff)).

### Исправлено

- Тип коэффициента Гёрцеля (`int32_t`), ограничение насыщения, `N` в демо,
  путь `include` в CI ([bbdab66](https://github.com/kostyk348/qdsp/commit/bbdab66)).

[Unreleased]: https://github.com/kostyk348/qdsp/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/kostyk348/qdsp/releases/tag/v0.1.0
