# Контекст проекта: Ядро Linux для Xiaomi Pad 6 Pro (`liuqin`)

Организация на GitHub: `https://github.com`
Платформа: Qualcomm SM8475 (Snapdragon 8+ Gen 1, семейство `waipio` / `cape`, GKI 5.10).
Цель: реверс-инжиниринг стоковых компонентов Xiaomi, восстановление и портирование драйверов, автономная компиляция ядра (`Image`), `dtb`/`dtbo` и модулей (`.ko`) с упаковкой через `AnyKernel3` (на базе Melt Kernel).

## Структура репозиториев в организации

### 1. Рабочие исходники для сборки (база LineageOS)
* **`Xiaomi-pad-6-pro-liuqin/android_kernel_xiaomi_sm8450`**
  * **Назначение:** Основное дерево исходного кода ядра Linux 5.10 (компилируется в бинарник `Image`). Сюда вносятся восстановленные патчи и драйверы под `liuqin`.
* **`Xiaomi-pad-6-pro-liuqin/android_kernel_xiaomi_sm8450-modules`**
  * **Назначение:** Внешние драйверы (Out-of-Tree), компилируемые в `.ko` модули. Внутри (`qcom/opensource/`) уже находятся все нужные драйверы: Wi-Fi (`wlan/qcacld-3.0`, `qca-wifi-host-cmn`, `fw-api`), графика/дисплей (`display-drivers`), камера (`camera-kernel`), звук (`audio-kernel`), видеокодеки и сеть.
* **`Xiaomi-pad-6-pro-liuqin/android_kernel_xiaomi_sm8450-devicetrees`**
  * **Назначение:** Исходные файлы деревьев устройств (`.dts` / `.dtsi`), компилируемые и объединяемые (`merge_dtbs.py`) в `dtb.img` и `dtbo.img`.

### 2. Референсы для реверс-инжиниринга и восстановления кода
* **`Xiaomi-pad-6-pro-liuqin/Xiaomi_Kernel_OpenSource`** (основная рабочая ветка: `liuqin-t-oss`) *
* и вот репозиторий дополнительный Xiaomi-pad-6-pro-liuqin/kernel_devicetree (основная рабочая ветка: `liuqin-t-oss`)
  * **Назначение:** Официальный монолитный дамп исходников ядра от Xiaomi для Pad 6 Pro (Android 13). Используется для поиска дельта-изменений Xiaomi и портирования отсутствующих в LineageOS драйверов (зарядка, термалы, стилус, дисплей, тачскрин).
* **`Xiaomi-pad-6-pro-liuqin/android_device_xiaomi_liuqin-kernel`**
  * **Назначение:** Дамп готовых скомпилированных бинарников из стоковой прошивки (HyperOS). Содержит стоковый `Image`, набор проприетарных `.ko` модулей, `dtb`/`dtbo`, а также `System.map` и `Module.symvers` для дизассемблирования в Ghidra/IDA и сверки экспортируемых символов ядра.
* **`Xiaomi-pad-6-pro-liuqin/android_vendor_qcom_proprietary_devicetree`**
  * **Назначение:** Проприетарные деревья устройств Qualcomm (`.dts`/`.dtsi`). Используется для сверки и восстановления аппаратной разметки `liuqin` (GPIO, регуляторы питания, шины I2C/SPI, датчики).

### 3. Вспомогательные / устаревшие репозитории в организации (не используются в основной сборке)
* **`Xiaomi-pad-6-pro-liuqin/android_kernel_qcom_sm8450-modules`** — базовые модули QCOM (дублируют `android_kernel_xiaomi_sm8450-modules`).
* **`Xiaomi-pad-6-pro-liuqin/android_hardware_qcom_wlan`** — userspace HAL для Wi-Fi (уровень ОС Android, не ядро).
* **`Xiaomi-pad-6-pro-liuqin/android_vendor_qcom_opensource_interfaces`** — AIDL/HIDL интерфейсы прошивки (уровень ОС Android, не ядро).
