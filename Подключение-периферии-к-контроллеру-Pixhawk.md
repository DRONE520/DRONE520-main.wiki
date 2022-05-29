**Pixhawk** (также PX4FMU) — проект по созданию открытого аппаратного обеспечения для полетного контроллера квадрокоптеров и других БПЛА.
Полетные контроллеры Pixhawk содержат следующий набор оборудования:

* Микроконтроллер на базе ядра ARM Cortex M4, например, STM32F427 на Pixhawk 1.
* Дополнительный микроконтроллер, предусмотренный на случай отказа основного.
* Гироскоп, акселерометр, магнитометр.
* Барометр.
* Яркий светодиод, который может сигнализировать о текущем состоянии, режиме и неполадках контроллера.

Также возможно подключение дополнительной периферии через интерфейсы [UART](https://ru.wikipedia.org/wiki/%D0%A3%D0%BD%D0%B8%D0%B2%D0%B5%D1%80%D1%81%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9_%D0%B0%D1%81%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%BD%D1%8B%D0%B9_%D0%BF%D1%80%D0%B8%D1%91%D0%BC%D0%BE%D0%BF%D0%B5%D1%80%D0%B5%D0%B4%D0%B0%D1%82%D1%87%D0%B8%D0%BA), [CAN](https://ru.wikipedia.org/wiki/Controller_Area_Network), [I²C](https://ru.wikipedia.org/wiki/I%C2%B2C), [SPI](https://ru.wikipedia.org/wiki/Serial_Peripheral_Interface) и другие.

## Периферийные устройства контроллера полета:

**[1. GPS и компас.](https://docs.px4.io/master/en/gps_compass/)**

PX4 поддерживает глобальные навигационные спутниковые системы (GNSS) (включая GPS, ГЛОНАСС, Galileo, BeiDou, QZSS и SBAS) с использованием приемников, которые обмениваются данными по протоколам u-blox, MTK Ashtech или Emlid или через UAVCAN. Он также поддерживает кинематические GPS-приемники реального времени (RTK), которые расширяют возможности GPS-систем до сантиметровой точности.

PX4 можно использовать со следующими компонентами компаса (магнитометрами): Bosch BMM 150 MEMS (через шину I2C), HMC5883 / HMC5983 (I2C или SPI), IST8310 (I2C) и LIS3MDL (I2C или SPI). Можно подключить до 4 внутренних или внешних магнитометров, хотя фактически только один будет использоваться в качестве источника курса. 

![GPS/компас](https://docs.px4.io/master/assets/img/gps_compass.34866df8.jpg)

** Настройка оборудования.**

Инструкции по подключению GPS (и компаса, если он есть) обычно предоставляются производителем. Контроллеры серии Pixhawk обычно имеют четко обозначенный порт для подключения GPS, а компас подключается либо к порту/шине I2C, либо к SPI (в зависимости от устройства). ARK GPS, ARK RTK GPS, Zubax GNSS 2, CubePilot Here3 CAN GNSS GPS (M8N) и Avionics Anonymous GNSS/Mag также можно подключить через UAVCAN.
> Обратите внимание на распиновку при подключении модуля GPS. Хотя все они совместимы с программным обеспечением, существует несколько различных порядков контактов.

**Конфигурация GNSS**
«Стандартная» конфигурация GPS представлена ​​ниже. Дополнительная конфигурация конкретного устройства может быть предоставлена ​​в PX4 или документации производителя устройства (например, [Trimble MB-Two > Configuration](https://docs.px4.io/master/en/gps_compass/rtk_gps_trimble_mb_two.html#configuration)).
> Протокол GPS, ожидаемый PX4, по умолчанию имеет значение u-blox (по умолчанию другие типы GPS, такие как Trimble, Emlid, MTK, не будут обнаружены). Протокол можно настроить с помощью GPS_x_PROTOCOL.

**Настройка основного GPS**
Конфигурация GPS на Pixhawk выполняется прозрачно для пользователя — просто подключите модуль GPS к порту с маркировкой GPS , и все должно работать.
> [Конфигурация последовательного порта](https://docs.px4.io/master/en/peripherals/serial_configuration.html#default_port_mapping) по умолчанию работает для большинства устройств. Если вы используете Trimble MB-Two , вам потребуется изменить конфигурацию, чтобы явно установить скорость 115200 бод.

**Настройка вторичного GPS (двойная система GPS).**
Чтобы использовать дополнительный GPS, подключите его к любому свободному порту, а затем выполните настройку последовательного порта , чтобы назначить [GPS_2_CONFIG](https://docs.px4.io/master/en/advanced_config/parameter_reference.html#GPS_2_CONFIG) для выбранного порта.

Следующие шаги показывают, как настроить дополнительный GPS на `TELEM 2` порту в QGroundControl:
1. Найдите и установите для параметра GPS_2_CONFIG значение TELEM 2.
   * Откройте QGroundControl и перейдите в раздел «Настройка транспортного средства (ТС)» > «Параметры».
   * Выберите вкладку GPS (1), затем откройте параметр GPS_2_CONFIG (2) и выберите TELEM 2 из выпадающего списка (3).

![картинка1](https://docs.px4.io/master/assets/img/qgc_serial_config_example.286038e9.png)

2. Перезагрузите ТС, чтобы другие параметры стали видны.
3. Выберите вкладку **Serial** и откройте параметр `SER_TEL2_BAUD` ( TELEM 2 скорость передачи порта): установите для него значение _Auto_.

![картинка2](https://docs.px4.io/master/assets/img/qgc_serial_baudrate_example.ddc34059.png)

После настройки второго порта GPS:

Настройте средство оценки ECL/EKF2 для смешивания данных из обеих систем GPS. Подробные инструкции см. в разделе [Использование ECL EKF > Двойные приемники.](https://docs.px4.io/master/en/advanced_config/tuning_the_ecl_ekf.html#dual-receivers)

**Настройка GPS в качестве источника курса**

При использовании GPS в качестве источника курса вам необходимо настроить следующие параметры:

| Parameter  |     Setting             |
| ---------------------- | ----------------------- |
| [GPS_YAW_OFFSET](https://docs.px4.io/master/en/advanced_config/parameter_reference.html#GPS_YAW_OFFSET) | Угол, образуемый базовой линией (линия между двумя GPS-антеннами) относительно оси x ТС (ось спереди/сзади, как показано [здесь](https://docs.px4.io/master/en/config/flight_controller_orientation.html#calculating-orientation)). |
| [EKF2_AID_MASK](https://docs.px4.io/master/en/advanced_config/parameter_reference.html#EKF2_AID_MASK) |Установите позицию бита 7 "GPS yaw fusion" в 1(т.е. добавьте 128 к значению параметра). |

**[2. Телеметрические радиостанции/модемы.](https://docs.px4.io/master/en/telemetry/)**

Радиостанции телеметрии могут (опционально) использоваться для обеспечения беспроводного соединения MAVLink между наземной станцией управления, такой как QGroundControl, и транспортным средством, работающим под управлением PX4. Это позволяет настраивать параметры во время полета аппарата, проверять телеметрию в режиме реального времени, менять миссию на лету и т.д.

PX4 поддерживает несколько типов телеметрических радиостанций:
1. [Прошивка на основе SiK Radio](https://docs.px4.io/master/en/telemetry/sik_radio.html) (в общем случае должно работать любое радио с интерфейсом UART).
   * [Радиотелеметрия RFD900](https://docs.px4.io/master/en/telemetry/rfd900_telemetry.html).
   * [Телеметрическое радио HolyBro SiK](https://docs.px4.io/master/en/telemetry/holybro_sik_radio.html)
2. [Телеметрия Wi-Fi](https://docs.px4.io/master/en/telemetry/telemetry_wifi.html).
3. [Последовательная телеметрическая радиосвязь Microhard](https://docs.px4.io/master/en/telemetry/microhard_serial.html).
   * [Последовательная телеметрическая радиостанция ARK Electron Microhard](https://docs.px4.io/master/en/telemetry/ark_microhard_serial.html).
   * [Телеметрическая радиостанция Holybro Microhard P900](https://docs.px4.io/master/en/telemetry/holybro_microhard_p900_radio.html).
4. Последовательная телеметрическая радиосвязь XBee.
   * [Радиотелеметрия HolyBro XBP9X](https://docs.px4.io/master/en/telemetry/holybro_xbp9x_radio.html).
5. Серийная телеметрическая радиостанция CUAV.
   * [Радиотелеметрия CUAV P8](https://docs.px4.io/master/en/telemetry/cuav_p8_radio.html).

Протокол PX4 совместим с [SiK Radio](https://docs.px4.io/master/en/telemetry/sik_radio.html) и, как правило, работает сразу после распаковки (хотя вам может потребоваться изменить/использовать соответствующий разъем).

Телеметрия Wi-Fi обычно имеет меньший радиус действия, более высокую скорость передачи данных и упрощает поддержку FPV/видеопотоков. Одним из преимуществ WiFi-радиостанций является то, что вам нужно приобрести только один радиомодуль для вашего ТС (при условии, что наземная станция уже имеет WiFi).

> PX4 не поддерживает подключение USB-модуля LTE к полетному контроллеру (и отправку трафика MAVLink через Интернет). Однако вы можете подключить модуль LTE к компьютеру-компаньону и использовать его для маршрутизации трафика MAVLink с полетного контроллера. Дополнительные сведения см. в разделе: [Компьютерные периферийные устройства-компаньоны > Телефония для передачи данных](https://docs.px4.io/master/en/peripherals/companion_computer_peripherals.html#data_telephony).

**[3. Датчики расстояния (дальномеры).](https://docs.px4.io/master/en/sensor/rangefinders)**

Датчики расстояния обеспечивают измерение расстояния, которое можно использовать для отслеживания местности , удержания на местности (т. е. точного зависания для фотографирования), улучшения поведения при посадке ( помощь по дальности ), предупреждения о нормативных ограничениях высоты, предотвращения столкновений и т. д.

**Поддерживаемые дальномеры:**

* [ARK Flow](https://docs.px4.io/master/en/uavcan/ark_flow.html) — это модуль датчика времени пролета (ToF) и оптического потока с открытым исходным кодом, который способен измерять расстояния от 8 см до 30 м. Его можно подключить к полетному контроллеру через порт CAN1, что позволяет подключать дополнительные датчики через порт CAN2. Он работает с прошивкой PX4, поддерживает обновление прошивки UAVCAN и упакован в крошечный форм-фактор.

* [VL53L1X](http://www.holybro.com/product/vl53l1x/) — это современный Time-of-Flight (ToF) лазерный датчик дальности, расширяющий семейство продуктов ST FlightSense™. Это самый быстрый миниатюрный датчик ToF на рынке с точным диапазоном до 4 м и быстрой частотой до 50 Гц. Он поставляется с 4-контактным разъемом JST GHR, который совместим с портом I2C на Pixhawk 4 , Pixhawk 5X и других полетных контроллерах, соответствующих стандарту разъема Pixhawk.

* [Lidar-Lite](https://docs.px4.io/master/en/sensor/lidar_lite.html) — это компактный высокопроизводительный оптический дальномер. Он имеет диапазон датчика от 5 см до 40 м и может быть подключен к портам PWM или I2C.

* [MaxBotix I2CXL-MaxSonar-EZ](https://www.maxbotix.com/product-category/i2cxl-maxsonar-ez-products) — имеет ряд дальномеров на основе сонара относительно малого радиуса действия, которые подходят для вспомогательного взлета / посадки и предотвращения столкновений. Их можно подключить через порт I2C.

[и т.д.](https://docs.px4.io/master/en/sensor/rangefinders)

**MaxBotix I2CXL-MaxSonar-EZ**

Дальномеры включаются с помощью параметра [SENS_EN_MB12XX](https://docs.px4.io/master/en/advanced_config/parameter_reference.html#SENS_EN_MB12XX).

Линейка I2CXL-MaxSonar-EZ позволяет использовать до 127 датчиков на одной шине через интерфейс I2C. Эти ультразвуковые дальномеры предлагают разрешение 1 см, работу от 3,0 до 5,5 В постоянного тока, высокую выходную мощность, подавление шума и автоматическую калибровку. Полные технические характеристики см. в [техническом описании](https://www.maxbotix.com/documents/I2CXL-MaxSonar-EZ_Datasheet.pdf).

**Распиновка I2CXL-MaxSonar-EZ**

* **GND**: Возврат для источника питания постоянного тока. GND (и V+) должен быть свободным от пульсаций и помех для лучшей работы.
* **V+**: Работает от 3 В постоянного тока до 5,5 В постоянного тока. Среднее потребление тока при работе с напряжением 3,3 В составляет 2,7 мА (пиковое значение 50 мА), а при напряжении 5 В рабочий ток составляет 4,4 мА (пиковое значение 100 мА) соответственно. Пиковый ток используется во время передачи импульса сонара.
* **Pin 5-SCL (I2C Clock)**: Это линия синхронизации для связи I2C. Эти датчики поддерживают тактовые частоты I2C до 400 кГц при условии, что ведущее устройство поддерживает растяжку тактовой частоты. Без растягивания часов устройства могут работать на скорость до 50кГц.
* **Pin 4-SDA (I2C Data)**: Это линия данных для связи I2C. Эти датчики работают как ведомые устройства I2C.
* **Pin 3-Not Used**: Этот пин не используется.
* **Pin 2-Address Announce / Status**: Пока датчик выполняет считывание диапазона, на этом выводе устанавливается высокий уровень, а связь I2C игнорируется. Во время работы без дальности этот вывод удерживается низким, и датчик прослушивает входящие сообщения I2C. При желании пользователи могут опрашивать этот контакт, чтобы определить, завершил ли датчик свой цикл измерения дальности и готов ли он сообщить последнюю информацию о дальности.
Во время включения питания этот вывод будет обеспечивать представление ширины импульса текущего адреса датчика с длиной ~ 100 микросекунд на цифру. (Адрес по умолчанию 224 будет объявляться импульсом длиной 22 400 микросекунд).
* **Pin 1-Temporary Default**: При включении проверяется состояние этого вывода; если оставить высокий уровень или отключить, датчик будет использовать адрес, хранящийся в памяти, для связи I2C. При низком уровне датчик будет использовать свой адрес по умолчанию для текущего цикла питания.

![распиновка дальномера](https://sun9-43.userapi.com/impf/_TX_q4pvELQFlnQDuBsQ36BymCaY9062-Q4s7A/BGtv1WKYu2U.jpg?size=1052x399&quality=96&sign=b46399f5811471535d3c56b5114a6f09&type=album)

[Контакты I2C A](https://www.mathworks.com/help/supportpkg/px4/ref/bus-mapping.html)
[Распиновка портов PX4](http://www.holybro.com/manual/Pixhawk4-Pinouts.pdf)

**Конфигурация/настройка**

Дальномеры обычно подключаются либо к последовательному (PWM), либо к порту I2C (в зависимости от драйвера устройства) и включаются на порте путем установки определенного параметра.

Настройка аппаратного и программного обеспечения для каждого датчика расстояния описана в отдельных темах.

Общая конфигурация, общая для всех датчиков расстояния , охватывающая как физическую настройку, так и использование, приведена ниже.

**Общая конфигурация**

Общая конфигурация дальномера задается параметрами [EKF2_RNG_* ](https://docs.px4.io/master/en/advanced_config/parameter_reference.html#EKF2_RNG_AID). К ним относятся:

* [EKF2_RNG_POS_X](https://docs.px4.io/master/en/advanced_config/parameter_reference.html#EKF2_RNG_POS_X), [EKF2_RNG_POS_Y](https://docs.px4.io/master/en/advanced_config/parameter_reference.html#EKF2_RNG_POS_Y), [EKF2_RNG_POS_Z](https://docs.px4.io/master/en/advanced_config/parameter_reference.html#EKF2_RNG_POS_Z) - смещение дальномера от центра тяжести ТС по осям X, Y, Z.

* [EKF2_RNG_PITCH](https://docs.px4.io/master/en/advanced_config/parameter_reference.html#EKF2_RNG_PITCH) — значение 0 градусов (по умолчанию) соответствует дальномеру, который точно выровнен с вертикальной осью ТС (т. е. прямо вниз), а 90 градусов указывает, что дальномер направлен вперед. Простая тригонометрия используется для расчета расстояния до земли, если используется ненулевой шаг.

* [EKF2_RNG_DELAY](https://docs.px4.io/master/en/advanced_config/parameter_reference.html#EKF2_RNG_DELAY) - примерная задержка поступления данных от датчика на оценщик.

* [EKF2_RNG_SFE](https://docs.px4.io/master/en/advanced_config/parameter_reference.html#EKF2_RNG_SFE) - масштабатор шума, зависящий от дальности дальномера.

*  [EKF2_RNG_NOISE](https://docs.px4.io/master/en/advanced_config/parameter_reference.html#EKF2_RNG_NOISE) - шум измерения для слияния дальномера.

| Name  | Description | Min > Max (Incr.) | Default | Units |
| ---------------------- | ----------------------- | ---------------------- | ----------------------- |----------------------- |
|EKF2_RNG_AID (INT32)|Вспомогательный датчик дальности (Если этот параметр включен, то оценщик будет использовать измерения дальномера для оценки своей высоты, даже если датчик дальности не является основным источником высоты.)| | 1 | |
|EKF2_RNG_A_HMAX (FLOAT)|Максимальная абсолютная высота (высота над уровнем земли), разрешенная для режима дальномера. (If the vehicle absolute altitude exceeds this value then the estimator will not fuse range measurements to estimate it's height. This only applies when range aid mode is activated (EKF2_RNG_AID = enabled).)|1.0 > 10.0|5.0|m|
|EKF2_RNG_A_VMAX (FLOAT)|Максимальная горизонтальная скорость, разрешенная для режима помощи при дальности. |0.1 > 2|1.0|m/s|
|EKF2_RNG_DELAY (FLOAT)| Задержка измерения дальномера относительно измерений IMU **Reboot required**: true|0 > 300|5|ms|
|EKF2_RNG_NOISE (FLOAT)|Measurement noise for range finder fusion|0.01 > ?|0.1|m|
|EKF2_RNG_PITCH (FLOAT)|Range sensor pitch offset|-0.75 > 0.75|0.0|rad|
|EKF2_RNG_POS_X (FLOAT)|Положение X начала координат дальномера в раме кузова (передняя ось с началом относительно центра тяжести ТС)||0.0|m|
|EKF2_RNG_POS_Y (FLOAT)|Y положение начала координат дальномера в раме кузова (правая ось относительно центра тяжести ТС)||0.0|m|
|EKF2_RNG_POS_Z (FLOAT)|Z положение начала координат дальномера в раме кузова (ось вниз с началом относительно центра тяжести ТС)||0.0|m|
|EKF2_RNG_QLTY_T (FLOAT)|Минимальная продолжительность, в течение которой сообщаемое качество сигнала дальномера должно быть ненулевым, чтобы его можно было признать достоверным.|0.1 > 5|1.0|s|
|EKF2_RNG_SFE (FLOAT)|Range finder range dependant noise scaler. Комментарий: Определяет увеличение шума дальномера с расстоянием.|0.0 > 0.2|0.05|m/m|


параметры прописываются: PX4-Autopilot/ROMFS/px4fmu_common/init.d/airframes

**Изменение параметра.**

Чтобы изменить значение параметра, нажмите на строку параметра в группе или списке поиска. Откроется боковое диалоговое окно, в котором вы можете обновить значение (это диалоговое окно также предоставляет дополнительную подробную информацию о параметре, в том числе о том, требуется ли перезагрузка, чтобы изменение вступило в силу).

![изменение параметра](https://docs.px4.io/master/assets/img/parameters_changing.5e0d3746.png)

> Когда вы нажимаете «Сохранить», параметр автоматически загружается в подключенное транспортное средство. В зависимости от параметра вам может потребоваться перезагрузить контроллер полета, чтобы изменения вступили в силу.

**Инструменты.**

Вы можете выбрать дополнительные параметры в меню «Инструменты» в верхней правой части экрана.

![инструменты](https://docs.px4.io/master/assets/img/parameters_tools_menu.c4a7442b.png)

* Refresh - jбновить значения параметров, повторно запросив их все у ТС.

* Reset all to defaults - cбросить все параметры к исходным значениям по умолчанию.

* Load from/Save to file ... - загрузить параметры из существующего файла или сохранить текущие настройки параметров в файл.

* Clear RC to Param - This clears all associations between RC transmitter controls and parameters. For more information see: [Настройка радио > Каналы настройки параметров.](https://docs.px4.io/master/en/config/radio.html#param-tuning-channels)

* Reboot Vehicle - перезагрузить ТС (требуется после изменения некоторых параметров).

**Тестирование.**

Для тестирования дальномера необходимо включить модуль [distance_sensor](https://github.com/PX4/PX4-Autopilot/tree/master/src/drivers/distance_sensor/mb12xx) в состав прошивки ([mb12xx](https://dev.px4.io/master/en/middleware/modules_driver_distance_sensor.html)).

Самый простой способ проверить дальномер — изменить диапазон и сравнить его со значениями, обнаруженными PX4. В разделах ниже показаны некоторые подходы к получению измеренного диапазона.

**QGroundControl MAVLink Inspector**

QGroundControl MAVLink Inspector позволяет просматривать сообщения, отправленные с ТС, включая `DISTANCE_SENSOR` информацию с дальномера. Основное различие между инструментами заключается в том, что инструмент «Анализ» может отображать значения в виде графика.

> Примечание

Отправляемые сообщения зависят от конфигурации ТС. Вы будете получать `DISTANCE_SENSOR` сообщения только в том случае, если на подключенном ТС установлен дальномер и он публикует значения датчиков.

Для просмотра выходных данных дальномера:

1. Откройте меню Q > Select Tool > Analyze Tools:

![Select Tools](https://docs.px4.io/master/assets/img/menu_analyze_tool.160c3594.png)

2. Выберите сообщение `DISTANCE_SENSOR` и установите флажок графика против `current_distance`. Затем инструмент нанесет результат:

![мя](https://docs.px4.io/master/assets/img/qgc_analyze_tool_distance_sensor.3dbf6b43.png)

**[Консоль QGroundControl MAVLink](https://docs.px4.io/master/en/sensor/rangefinders.html#qgroundcontrol-mavlink-console)**

`listener distance_sensor 5`

> Примечание

Консоль QGroundControl MAVLink работает при подключении к Pixhawk или другим целям NuttX, но не к симулятору. В Симуляторе вы можете запускать команды прямо в терминале.


[Моделирование.](https://docs.px4.io/master/en/sensor/rangefinders.html#simulation)

**[4. Тахометры (счетчики оборотов).](https://docs.px4.io/master/en/sensor/tachometers)**

Тахометры (также известные как датчики счетчика оборотов) настоятельно рекомендуются для рам несущих винтов, потому что они позволяют автопилоту обнаруживать сваливание или другую поломку несущего винта (для несущего винта именно вращение лопастей гарантирует подъемную силу, а не воздушную или путевую скорость).

В этом разделе перечислены датчики тахометра, поддерживаемые PX4. Более подробная информация об установке и настройке представлена ​​в разделах, указанных ниже.

![картинка3](https://docs.px4.io/master/assets/img/tfrpm01_electronics.8e8882e1.jpg)

**Поддерживаемое оборудование**

* [ThunderFly TFRPM01 Тахометр](https://docs.px4.io/master/en/sensor/thunderfly_tachometer.html) - это небольшая и низкая система, требующая счетчика оборотов. Сама плата не включает в себя фактический датчик, но может использоваться со многими различными типами датчиков/щупов для подсчета оборотов. Он имеет разъем I²C для подключения к PX4 и подключается к датчику через 3-контактный разъем. Он также имеет светодиод, который предлагает основную диагностическую информацию.

> Датчик TFRPM01 представляет собой аппаратное обеспечение с открытым исходным кодом, которое можно приобрести в компании [ThunderFly sro](https://www.thunderfly.cz/).(данные о производстве доступны [на GitHub](https://github.com/ThunderFly-aerospace/TFRPM01)).

**Настройка оборудования**

Плата оснащена (двумя проходными) разъемами I²C для подключения к PX4 и имеет 3-контактный разъем, который можно использовать для подключения к различным датчикам:

1. TFRPM01 можно подключить к любому порту I²C.
2. TFRPM01 имеет 3-контактный штекерный разъем (со входом с подтяжкой), который можно подключать к датчикам различных типов:
   * Аппаратному обеспечению датчика/зонда требуется импульсный сигнал. Входной сигнал принимает логику +5 В TTL или [открытый коллектор](https://en.wikipedia.org/wiki/Open_collector) выходы. Максимальная частота импульсов составляет 20 кГц при коэффициенте заполнения 50%.
   * Разъем пробника обеспечивает питание +5 В от шины I²C, максимальная мощность, которую можно использовать, ограничена RC-фильтром (подробности см. на схемах).

Электроника TFRPM01A оснащена сигнальным светодиодом, который можно использовать для проверки правильности подключения зонда. Светодиод загорается, когда импульсный вход заземлен или подвергается воздействию логического 0, поэтому вы можете проверить правильность работы пробника, просто вращая ротор вручную.

**Зонд датчика Холла**

Датчики Холла (с магнитным приводом) идеально подходят для суровых условий, когда грязь, пыль и вода могут контактировать с датчиком ротора.

![Холл](https://docs.px4.io/master/assets/img/hall_probe.07c8b646.jpg)

**Оптический сенсорный датчик**

Также можно использовать оптический датчик (и он может быть лучше, в зависимости от требований к измерению). Для генерации импульсов могут использоваться датчики как пропускающего, так и отражающего типов.

![сенсорный датчик](https://docs.px4.io/master/assets/img/transmissive_probe.e22256c4.jpg)

**Настройка программного обеспечения**

**Начальный драйвер**

Драйвер не запускается автоматически (в любом планере). Вам нужно будет запустить его вручную, либо с помощью консоли QGroundControl MAVLink или добавив драйвер в сценарий запуска на SD-карте.

Запустите драйвер из консоли с помощью команды:

`pcf8583 start -X -b <bus number>`

где:
* `-X` означает, что это внешняя шина.
* `<bus number>` номер шины, к которой подключено устройство.

**[5. Камера.](https://docs.px4.io/master/en/peripherals/camera.html)**

**[6. Оптический поток.](https://docs.px4.io/master/en/sensor/optical_flow)**

## Способы подключения периферийного оборудования:

**[Обзор схемы подключения](https://docs.px4.io/v1.9.0/en/assembly/quick_start_cuav_v5_nano.html)**

На изображении ниже показано, как подключить наиболее важные датчики и периферийные устройства (кроме выходов двигателя и сервопривода). Мы подробно рассмотрим каждый из них в следующих разделах.

![схема подключения](https://sun9-80.userapi.com/impf/QiSgU6haQOcJcSs_FcfzilN0YZVpRpey2xtEVQ/A50n4bJu5TQ.jpg?size=1223x621&quality=96&sign=0df9404dfafde0d10302fe244d225079&type=album)

**[GPS + компас + зуммер + предохранительный выключатель + светодиод](https://docs.px4.io/v1.9.0/en/assembly/quick_start_cuav_v5_nano.html)**

Подключите прилагаемый GPS со встроенным компасом, защитным выключателем, зуммером и светодиодом к порту GPS MODULE.
> GPS/компас должен быть установлен на раме как можно дальше от другой электроники, указателем направления к передней части ТС (отделение компаса от другой электроники уменьшит помехи).

![gps](https://docs.px4.io/v1.9.0/assets/flight_controller/pixhawk4/pixhawk4_compass_gps.jpg)

**Power**

Подключите выход платы управления питанием (PM board), которая входит в комплект, к одному из модулей POWER Pixhawk 4 с помощью 6-жильного кабеля. Вход PM 2~12S будет подключен к вашей батарее LiPo. Соединения платы управления питанием, включая подключение питания и сигналов к регуляторам скорости и сервоприводам, поясняются [в таблице данного раздела](https://docs.px4.io/v1.9.0/en/assembly/quick_start_pixhawk4.html#power). Обратите внимание, что плата PM не подает питание на сервоприводы через + и - контакты FMU PWM-OUT.

На изображении ниже показана плата управления питанием, поставляемая с Pixhawk 4.

![power](https://sun9-81.userapi.com/impf/GtBC7KNCQwlm4OOvOqRlfCJ7sB3D4IprhldupA/aYfinW4qzbg.jpg?size=1120x869&quality=96&sign=7b6957fe57bed726b17f129d69cb8856&type=album)

**Радиоуправление**

Радиосистема дистанционного управления (RC) требуется, если вы хотите вручную управлять своим транспортным средством (PX4 не требует радиосистемы для автономных режимов полета).

Вам нужно будет [выбрать совместимый передатчик/приемник](https://docs.px4.io/v1.9.0/en/getting_started/rc_transmitter_receiver.html), а затем связать их, чтобы они взаимодействовали (прочитайте инструкции, прилагаемые к вашему конкретному передатчику/приемнику).

В приведенных ниже инструкциях показано, как подключить различные типы приемников к Pixhawk 4:

* Приемники Spektrum/DSM или S.BUS подключаются к входу DSM/SBUS RC.

![Spectrum/DSM](https://docs.px4.io/v1.9.0/assets/flight_controller/pixhawk4/pixhawk4_receiver_sbus.png)

* Приемники PPM подключаются к входному порту PPM RC.

![PPM](https://docs.px4.io/v1.9.0/images/pixhawk_4_receiver_ppm.png)

* Приемники PPM и PWM, которые имеют отдельный провод для каждого канала, должны подключаться к порту PPM RC через кодировщик PPM, [подобный этому](http://www.getfpv.com/radios/radio-accessories/holybro-ppm-encoder-module.html) (приемники PPM-Sum используют один сигнальный провод для всех каналов).

**Телеметрические радиостанции**

Телеметрические радиостанции могут использоваться для связи и управления транспортным средством в полете с наземной станции (например, вы можете направить БПЛА в определенную позицию или загрузить новую миссию).

Автомобильное радио должно быть подключено к порту TELEM1 , как показано ниже (при подключении к этому порту дальнейшая настройка не требуется). Другая радиостанция подключается к компьютеру наземной станции или мобильному устройству (обычно через USB).

![телеметрия](https://docs.px4.io/v1.9.0/assets/flight_controller/pixhawk4/pixhawk4_telemetry_radio.jpg)

**Моторы**

Двигатели/сервоприводы подключаются к портам I/O PWM OUT ( MAIN ) и FMU PWM OUT ( AUX ) в порядке, указанном для вашего ТС в [Справочнике по планеру](https://docs.px4.io/v1.9.0/en/airframes/airframe_reference.html).

## [Обзор шины I2C](https://docs.px4.io/master/en/sensor_bus/i2c_general.html#i2c-bus-peripherals)

**[I²C](https://en.wikipedia.org/wiki/I%C2%B2C)** — [последовательная](https://ru.wikipedia.org/wiki/%D0%9F%D0%BE%D1%81%D0%BB%D0%B5%D0%B4%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8C%D0%BD%D0%B0%D1%8F_%D0%BF%D0%B5%D1%80%D0%B5%D0%B4%D0%B0%D1%87%D0%B0_%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85) асимметричная [шина](https://ru.wikipedia.org/wiki/%D0%A8%D0%B8%D0%BD%D0%B0_(%D0%BA%D0%BE%D0%BC%D0%BF%D1%8C%D1%8E%D1%82%D0%B5%D1%80)) для связи между [интегральными схемами](https://ru.wikipedia.org/wiki/%D0%98%D0%BD%D1%82%D0%B5%D0%B3%D1%80%D0%B0%D0%BB%D1%8C%D0%BD%D0%B0%D1%8F_%D1%81%D1%85%D0%B5%D0%BC%D0%B0) внутри [электронных приборов](https://ru.wikipedia.org/wiki/%D0%AD%D0%BB%D0%B5%D0%BA%D1%82%D1%80%D0%BE%D0%BD%D0%BD%D0%BE%D0%B5_%D1%83%D1%81%D1%82%D1%80%D0%BE%D0%B9%D1%81%D1%82%D0%B2%D0%BE). Использует две двунаправленные линии связи (SDA и SCL), применяется для соединения низкоскоростных [периферийных компонентов](https://ru.wikipedia.org/wiki/%D0%9F%D0%B5%D1%80%D0%B8%D1%84%D0%B5%D1%80%D0%B8%D0%B9%D0%BD%D0%BE%D0%B5_%D1%83%D1%81%D1%82%D1%80%D0%BE%D0%B9%D1%81%D1%82%D0%B2%D0%BE) с [процессорами](https://ru.wikipedia.org/wiki/%D0%9F%D1%80%D0%BE%D1%86%D0%B5%D1%81%D1%81%D0%BE%D1%80) и [микроконтроллерами](https://ru.wikipedia.org/wiki/%D0%9C%D0%B8%D0%BA%D1%80%D0%BE%D0%BA%D0%BE%D0%BD%D1%82%D1%80%D0%BE%D0%BB%D0%BB%D0%B5%D1%80) (например, на материнских платах, во встраиваемых системах, в мобильных телефонах).

Pixhawk/PX4 поддерживает его для:

* Подключение внешних компонентов, для которых требуется более высокая скорость передачи данных, чем обеспечивается строгим последовательным интерфейсом UART: например, дальномеры.

* Совместимость с периферийными устройствами, поддерживающими только I2C.

* Разрешение нескольким устройствам подключаться к одной шине (полезно для экономии портов). Например, светодиоды, компас, дальномеры и т. д.

I2C позволяет нескольким ведущим устройствам подключаться к нескольким подчиненным устройствам, используя только 2 провода для каждого соединения (SDA, SCL). Теоретически шина может поддерживать 128 устройств, доступ к каждому из которых осуществляется по уникальному адресу.

> UAVCAN обычно предпочтительнее там, где требуется более высокая скорость передачи данных, а также на более крупных транспортных средствах, где датчики установлены дальше от контроллера полета.

**[Интеграция устройств I2C](https://docs.px4.io/v1.test_r2/en/sensor_bus/i2c.html#integrating-i2c-devices)**

Драйверы должны включать `#include <drivers/device/i2c.h>`, затем предоставить реализацию абстрактного базового класса, `I2C` определенного в `I2C.hpp` для целевого оборудования (т.е. для [NuttX](https://github.com/PX4/PX4-Autopilot/blob/master/src/lib/drivers/device/nuttx/I2C.hpp)).

Ниже приведены основные методы реализованные в `I2C.сpp` и необходимые для работы с шиной I2C:

     int I2C::init()
     {
        int ret = PX4_ERROR;
	unsigned bus_index;

	// attach to the i2c bus
	_dev = px4_i2cbus_initialize(get_device_bus());

	if (_dev == nullptr) {
		DEVICE_DEBUG("failed to init I2C");
		ret = -ENOENT;
		goto out;
	}

	// the above call fails for a non-existing bus index,
	// so the index math here is safe.
	bus_index = get_device_bus() - 1;

	// abort if the max frequency we allow (the frequency we ask)
	// is smaller than the bus frequency
	if (_bus_clocks[bus_index] > _frequency) {
		(void)px4_i2cbus_uninitialize(_dev);
		_dev = nullptr;
		DEVICE_LOG("FAIL: too slow for bus #%u: %u KHz, device max: %" PRIu32 " KHz)",
			   get_device_bus(), _bus_clocks[bus_index] / 1000, _frequency / 1000);
		ret = -EINVAL;
		goto out;
	}

	// set frequency for this instance once to the bus speed
	// the bus speed is the maximum supported by all devices on the bus,
	// as we have to prioritize performance over compatibility.
	// If a new device requires a lower clock speed, this has to be
	// manually set via "fmu i2c <bus> <clock>" before starting any
	// drivers.
	// This is necessary as automatically lowering the bus speed
	// for maximum compatibility could induce timing issues on
	// critical sensors the adopter might be unaware of.

	// set the bus frequency on the first access if it has
	// not been set yet
	if (_bus_clocks[bus_index] == 0) {
		_bus_clocks[bus_index] = _frequency;
	}

	// call the probe function to check whether the device is present
	ret = probe();

	if (ret != OK) {
		DEVICE_DEBUG("probe failed");
		goto out;
	}

	// do base class init, which will create device node, etc
	ret = CDev::init();

	if (ret != OK) {
		DEVICE_DEBUG("cdev init failed");
		goto out;
	}

	// tell the world where we are
	DEVICE_DEBUG("on I2C bus %d at 0x%02x (bus: %u KHz, max: %" PRIu32 " KHz)",
		     get_device_bus(), get_device_address(), _bus_clocks[bus_index] / 1000, _frequency / 1000);
    out:

	
        if ((ret != OK) && (_dev != nullptr)) {
		px4_i2cbus_uninitialize(_dev);
		_dev = nullptr;
	}

	return ret;}


transfer выполняет транзакцию I2C на устройстве. По крайней мере один из send_len и recv_len должен быть ненулевым.

@param send  - указатель на байты для отправки.

@param send_len - количество байтов для отправки.

@param recv - указатель на буфер для полученных байтов.

@param recv_len - количество байтов для получения.

@return OK, если передача прошла успешно, -errno в противном случае.

     int I2C::transfer(const uint8_t *send, const unsigned send_len, uint8_t *recv, const unsigned recv_len)
     {

	int ret = PX4_ERROR;
	unsigned retry_count = 0;

	if (_dev == nullptr) {
		PX4_ERR("I2C device not opened");
		return PX4_ERROR;
	}

	do {
		DEVICE_DEBUG("transfer out %p/%u  in %p/%u", send, send_len, recv, recv_len);

		i2c_msg_s msgv[2] {};
		unsigned msgs = 0;

		if (send_len > 0) {
			msgv[msgs].frequency = _bus_clocks[get_device_bus() - 1];
			msgv[msgs].addr = get_device_address();
			msgv[msgs].flags = 0;
			msgv[msgs].buffer = const_cast<uint8_t *>(send);
			msgv[msgs].length = send_len;
			msgs++;
		}

		if (recv_len > 0) {
			msgv[msgs].frequency = _bus_clocks[get_device_bus() - 1];
			msgv[msgs].addr = get_device_address();
			msgv[msgs].flags = I2C_M_READ;
			msgv[msgs].buffer = recv;
			msgv[msgs].length = recv_len;
			msgs++;
		}

		if (msgs == 0) {
			return -EINVAL;
		}

		int ret_transfer = I2C_TRANSFER(_dev, &msgv[0], msgs);

		if (ret_transfer != 0) {
			DEVICE_DEBUG("I2C transfer failed, result %d", ret_transfer);
			ret = PX4_ERROR;

		} else {
			// success
			ret = PX4_OK;
			break;
		}

		/* if we have already retried once, or we are going to give up, then reset the bus */
		if ((retry_count >= 1) || (retry_count >= _retries)) {
                #if defined(CONFIG_I2C_RESET)

			I2C_RESET(_dev);

                 #endif // CONFIG_I2C_RESET

		}

	} while (retry_count++ < _retries);

	return ret;}


Драйверы также должны включать заголовки для своего типа устройства (`drv_*.h`) в [/src/drivers/](https://github.com/PX4/PX4-Autopilot/tree/master/src/drivers)- например, [`drv_baro.h` ](https://github.com/PX4/PX4-Autopilot/blob/master/src/drivers/drv_baro.h).

Далее представлены основные этапы написания драйвера, на примере драйвера [mb12xx](https://github.com/PX4/PX4-Autopilot/blob/master/src/drivers/distance_sensor/mb12xx/mb12xx.cpp).

Конфигурационные константы:

       #define MB12XX_BASE_ADDR                        0x70   // 7-bit address is 0x70 = 112. 8-bit address is 0xE0 = 224.
       #define MB12XX_MIN_ADDR                         0x5A   // 7-bit address is 0x5A = 90.  8-bit address is 0xB4 = 180.
       #define MB12XX_BUS_SPEED                        100000 // 100kHz bus speed.

Регистрация адресов:

       #define MB12XX_TAKE_RANGE_REG                   0x51 // Measure range Register.
       #define MB12XX_SET_ADDRESS_1                    0xAA // Change address 1 Register.
       #define MB12XX_SET_ADDRESS_2                    0xA5 // Change address 2 Register.

Ограничения по устройствам:

       #define MB12XX_MEASURE_INTERVAL                 100_ms // 60ms minimum for one sonar.
       #define MB12XX_INTERVAL_BETWEEN_SUCCESIVE_FIRES 100_ms // 30ms minimum between each sonar measurement (watch out for interference!)


Класс MB12XX является публичным наследником класса device::I2C.

Вывод основной информации о драйвере:

       void print_status() override;

Устанавливает новый адрес устройства.

@param address - новый адрес датчика, который необходимо установить: 200-224 только четные адреса.

@return возвращает PX4_OK в случае успеха, PX4_ERROR в противном случае.

       int  set_address ( const  uint8_t address = MB12XX_BASE_ADDR);

Собирает самые последние данные измерений датчиков с шины i2c.

       int collect();

       int _measure_interval{MB12XX_MEASURE_INTERVAL};	// Initialize the measure interval for a single sensor.
       int _sensor_index{0};	// Initialize counter for cycling i2c adresses to zero.
       int _sensor_count{0};

Передача данных с шины:

	int ret_val = transfer(nullptr, 0, &val[0], 2);





Чтобы включить драйвер в прошивку, вы должны добавить драйвер в файл `cmake` для конкретной платы, который соответствует цели, для которой вы хотите выполнить сборку:

`drivers/sf1xx`

> Например, вы можете посмотреть/найти этот драйвер в [файле px4_fmu-v4_default](https://github.com/PX4/PX4-Autopilot/blob/master/boards/px4/fmu-v4/default.cmake) конфигурации.

**[Примеры драйверов I2C](https://docs.px4.io/v1.test_r2/en/sensor_bus/i2c.html#i2c-driver-examples)**

Чтобы найти примеры драйверов I2C, найдите i2c.h в [/src/drivers/](https://github.com/PX4/PX4-Autopilot/tree/master/src/drivers).

Вот несколько примеров:

* [drivers/sf1xx](https://github.com/PX4/PX4-Autopilot/tree/master/src/drivers/distance_sensor/sf1xx)- Драйвер I2C для [Lightware SF1XX LIDAR](https://docs.px4.io/v1.test_r2/en/sensor/sfxx_lidar.html).
* [drivers/ms5611](https://github.com/PX4/PX4-Autopilot/tree/master/src/drivers/barometer/ms5611)- Драйвер I2C для датчиков барометрического давления MS5611 и MS6507, подключенных через I2C (или SPI).

**Принцип подключения**

Шина I2C синхронная, состоит из двух линий: данных (SDA) и тактирования (SCL). Есть ведущий (master) и ведомые (slave). Инициатором обмена всегда выступает ведущий, обмен между двумя ведомыми невозможен. 

![Пример схемотехники шины I2C. Показаны один ведущий (master) и три ведомых (slave) устройства. Подтягивающие резисторы Rp обязательны](https://upload.wikimedia.org/wikipedia/commons/thumb/3/3e/I2C.svg/350px-I2C.svg.png)

Такты на линии SCL генерирует master. Линией SDA могут управлять как мастер, так и ведомый в зависимости от направления передачи. Единицей обмена информации является пакет, обрамленный уникальными условиями на шине, именуемыми стартовым и стоповым условиями. Мастер в начале каждого пакета передает один байт, где указывает адрес ведомого и направление передачи последующих данных. Данные передаются 8-битными словами. После каждого слова передается один бит подтверждения приема приемной стороной.

**[Принцип работы](https://ru.wikipedia.org/wiki/I%C2%B2C)**

![Тактировка последовательности передачи данных](https://upload.wikimedia.org/wikipedia/commons/thumb/6/64/I2C_data_transfer.svg/600px-I2C_data_transfer.svg.png)

I²C использует две двунаправленные линии, подтянутые к напряжению питания и управляемые через открытый коллектор или открытый сток — последовательная линия данных (SDA, англ. Serial DAta) и последовательная линия тактирования (SCL, англ. Serial CLock). Стандартные напряжения +5 В или +3,3 В, однако допускаются и другие.

Классическая адресация включает 7-битное адресное пространство с 16 зарезервированными адресами. Это означает, что разработчикам доступно до 112 свободных адресов для подключения периферии на одну шину.

Основной режим работы — 100 кбит/с; 10 кбит/с в режиме работы с пониженной скоростью. Также немаловажно, что стандарт допускает приостановку тактирования для работы с медленными устройствами.

**[Wiring](https://docs.px4.io/master/en/sensor_bus/i2c_general.html#wiring)**

I²C - шина с открытым стоком, что означает, что устройства заземляют линию данных. Он использует подтягивающий резистор, чтобы подтолкнуть его к лог.1 (состояние ожидания). Одна шина может подключаться к нескольким устройствам I2C. Отдельные устройства подключаются без пересечения.

Для подключения (по стандарту dronecode) используются 4-жильные кабели, оснащенные разъемами JST-GH. Для обеспечения надежной связи и уменьшения перекрестных помех рекомендуется применять рекомендации [по скручиванию кабеля](https://docs.px4.io/master/en/assembly/cable_wiring.html#i2c-cables) и размещению подтягивающих резисторов.

[Кабели I²C](https://docs.px4.io/master/en/assembly/cable_wiring.html#i2c-cables)

Цвета кабелей от нескольких поставщиков указаны в следующей таблице.

| Signal  | Pixhawk Colors | ThunderFly colors | CUAV colors (I2C/CAN) |
| ---------------------- | ----------------------- | ---------------------- | ----------------------- |
|+5V|Red| Red| Red| 
|SCL| Black| Yellow| White| 
|SDA| Black| Green| Yellow| 
|GND| Black| Black| Black| 

[ Стандарт Dronecode ](https://github.com/pixhawk/Pixhawk-Standards/blob/master/DS-009%20Pixhawk%20Connector%20Standard.pdf)предполагает использование подтягивающего резистора 1,5 кОм для сигналов SDA и SCL в автопилоте.

**Скручивание кабеля**

Перекрестные помехи сигнала шины I2C и электромагнитная совместимость могут быть значительно улучшены путем правильного скручивания проводов кабеля. [Витые пары](https://en.wikipedia.org/wiki/Twisted_pair) особенно важны для проводки датчиков.

* 10 витков на каждую пару SCL/+5V и SDA/GND на 30 см длины кабеля.

![много витков](https://docs.px4.io/master/assets/img/i2c_jst-gh_cable.24f25e77.jpg)

* 4 витка обеих пар вместе на 30 см длины кабеля.

![мало витков](https://docs.px4.io/master/assets/img/i2c_jst-gh_connector.d1d4e5d7.jpg)

**Проверка состояния шины и устройства**

Полезным инструментом для анализа шины является [i2cdetect](https://docs.px4.io/master/en/modules/modules_command.html#i2cdetect). Здесь перечислены доступные устройства I2C по их адресам. Его можно использовать, чтобы узнать, доступно ли устройство на шине и может ли автопилот связаться с ним.

Инструмент можно запустить в терминале PX4 с помощью следующей команды:

`i2cdetect -b 1`

где номер шины указывается после параметра -b

[Шина I2C (обзор разработки)](https://docs.px4.io/master/en/sensor_bus/i2c_development.html#i2c-bus-development-overview)



