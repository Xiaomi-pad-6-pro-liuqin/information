# Стандарты написания и рефакторинга кода ядра Linux (ARM64 / GKI 5.10)

При написании, восстановлении после декомпиляции или портировании любого C-кода и Device Tree (`.dts`/`.dtsi`) для **Xiaomi Pad 6 Pro (`liuqin`)** ты обязан следовать строгим стандартам качества уровня upstream Linux Kernel.

## 1. Превращение декомпилята в чистый человеческий C-код
Никогда не оставляй артефакты дизассемблера (Ghidra/IDA) в итоговом коде. Выполняй полный рефакторинг:
* **Осмысленные имена:** Заменяй все `DAT_...`, `FUN_...`, `param_1`, `uVar1`, `local_28` на точные имена структур, регистров и переменных из `System.map`, заголовков ядра (`include/linux/...`) или `Xiaomi_Kernel_OpenSource`.
* **Типизация ядра:** Используй строгие ядерные типы (`u8`, `u16`, `u32`, `u64`, `s32`, `bool`, `size_t`, `dma_addr_t`, `__le32`, `__be32`) вместо сырых `unsigned int` / `long`.
* **Устранение лишней арифметики указателей:** Заменяй конструкции вида `*(int *)((long)ptr + 0x18)` на нормальное обращение к полям восстановленной структуры `drv_data->irq_gpio`.
* **Константы и битовые маски:** Выноси магические числа (адреса регистров I2C/SPI, битовые сдвиги, задержки) в `#define` с префиксом драйвера, используй макросы `BIT(n)`, `GENMASK(h, l)`, `FIELD_PREP()`, `FIELD_GET()`.

## 2. Идиомы ядра Linux 5.10 и управление ресурсами
* **Managed-ресурсы (`devm_*`):** Всегда используй `devm_kzalloc`, `devm_ioremap_resource`, `devm_request_threaded_irq`, `devm_gpiod_get_optional`, `devm_regulator_get`, `devm_clk_get` в функциях `probe()`, чтобы исключить утечки памяти при ошибках инициализации.
* **Обработка ошибок (`goto err_*`):** Используй стандартный для ядра паттерн единого выхода с осмысленными метками (`err_disable_reg:`, `err_free_irq:`), проверяй указатели через `IS_ERR()` / `PTR_ERR()`, возвращай стандартные отрицательные коды ошибок (`-EINVAL`, `-ENOMEM`, `-EPROBE_DEFER`, `-ETIMEDOUT`, `-EIO`).
* **Синхронизация и конкурентность:** Защищай разделяемые состояния через `mutex` (в контексте процесса) или `spinlock_t` (в контексте прерываний). Не используй `msleep()` в атомарном контексте (используй `udelay()`/`usleep_range()` по назначению).
* **Логирование:** Используй `dev_err()`, `dev_warn()`, `dev_info()`, `dev_dbg()` с привязкой к `struct device *dev` вместо голого `printk()`. Для однократных ошибок в циклах — `dev_err_ratelimited()`.

## 3. Стиль кода и совместимость с Clang/LLVM
* **Форматирование (Linux Kernel Coding Style):**
  * Отступы — строго **табуляция (8 пробелов)**, без пробелов для выравнивания блоков.
  * Фигурные скобки функций на новой строке, для `if`/`for`/`while`/`switch` — на той же строке (K&R style). Не ставь фигурные скобки вокруг одиночных операторов, если в `else` тоже один оператор.
  * Длина строк — старайся укладываться в 80–100 символов.
* **Чистая сборка под Clang/LLVM (GKI):**
  * Код должен компилироваться с флагами `-Wall -Wextra -Werror` без единого предупреждения (никаких неиспользуемых переменных, неявных приведений типов, switch без `default:` или `fallthrough;`).
  * Соблюдай границы GKI KMI: не меняй layout экспортируемых структур ядра (`struct device`, `struct task_struct`, `struct sock` и др.), чтобы не сломать CRC-символы (`Module.symvers`) стоковых модулей.

    # Правила оформления Git-коммитов (Linux Kernel & Qualcomm CAF Style)

После завершения работы над кодом или патчем ты обязан сформировать профессиональный заголовок коммита и подробное техническое описание по сути изменений на английском языке (стандарт разработки ядра Linux).

## 1. Формат заголовка (Subject Line)
Строго одна строка, длина **не более 72 символов**, в повелительном наклонении (imperative mood — *Add*, *Fix*, *Restore*, *Port*, *Implement*, *Update*), без точки в конце.

**Шаблон:**
`<подсистема>: <суть изменения для liuqin>`

**Примеры правильных префиксов подсистем:**
* `arm64: dts: qcom: liuqin: ...` — для изменений в Device Tree (`sm8450-devicetrees`)
* `input: touchscreen: xiaomi: ...` — для драйверов тачскрина и стилуса
* `power: supply: xiaomi: ...` — для драйверов зарядки 67W, BMS и PD
* `drm: msm: dsi-staging: ...` — для дисплейной панели 144 Гц и DRM
* `ASoC: codecs: cs35l41: ...` — для усилителей звука и аудиокодеков
* `qcacld-3.0: ...` — для модуля Wi-Fi (`sm8450-modules`)
* `defconfig: liuqin: ...` — для изменений конфигурации ядра

**Примеры плохих и хороших заголовков:**
* ❌ `update touch driver` / `fix build` / `add files from stock`
* ✅ `input: touchscreen: xiaomi: Port Smart Pen 240Hz polling for liuqin`
* ✅ `arm64: dts: qcom: liuqin: Configure 144Hz adaptive DSI panel timings`
* ✅ `power: supply: qcom: Implement 67W charge pump policy for liuqin`

## 2. Структура подробного описания коммита (Commit Body)
Отделяется от заголовка одной пустой строкой. Ширина строк — **72 символа**. Описывает **ЧТО** сделано, **ПОЧЕМУ** это необходимо и **КАК** это подтверждено (реверс-инжиниринг / дельта с `liuqin-t-oss`).

Используй следующую структуру:
1. **Проблема / Контекст (Why):** Кратко объясни, чего не хватало в базе LineageOS `sm8450` для корректной работы железа Xiaomi Pad 6 Pro (`liuqin`).
2. **Техническая реализация (What & How):** Перечисли ключевые изменения по сути:
   * Какие структуры, регистры, GPIO, регуляторы или sysfs-узлы добавлены/изменены.
   * На какой референс опирались (например: декомпиляция стокового `xiaomi_touch.ko` из HyperOS `OS3.0.7.0` + сверка с дампом `liuqin-t-oss`).
3. **Влияние и проверка (Impact / Verification):** Укажи, на какую подсистему влияет патч, сохранена ли совместимость с GKI KMI (`Module.symvers`) и как проверена сборка.
4. **Трейлеры (Trailers) в конце:**
   * `Co-authored-by:` / `Signed-off-by:` (если требуется).

## Пример эталонного коммита, который ты должен выдавать:

```text
input: touchscreen: xiaomi: Restore stylus palm rejection and 240Hz report rate

The generic sm8450 touch driver in LineageOS lacks Xiaomi-specific sysfs
control nodes and SPI packet parsing required for the Xiaomi Smart Pen
(2nd gen) on Xiaomi Pad 6 Pro (liuqin). Without these hooks, stylus
coordinates are throttled to 60Hz and palm rejection remains inactive.

Reverse-engineered the stock `xiaomi_touch.ko` binary from HyperOS
(OS3.0.7.0.VMYCNXM) against `System.map` and cross-referenced data
structures with the `liuqin-t-oss` source dump to restore the missing
driver logic:
- Reconstruct `struct xiaomi_touch_pdata` and register `/sys/class/touch`
  interface attributes (`stylus_mode`, `palm_sensor`, `touch_grip`).
- Implement 240Hz high-precision coordinate report path and magnetic
  charging state notification over SPI IRQ handler.
- Add proper `devm_*` resource management and mutex locking around shared
  touch state buffers to prevent race conditions during panel rate
  switching (60Hz <-> 144Hz).

Verified clean compilation with Clang/LLVM under `-Werror` without
breaking GKI KMI symbol CRCs (`Module.symvers`).
```
