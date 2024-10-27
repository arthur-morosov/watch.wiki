* Панель солнечной батареи (1v 80mA)

* Зарядное устройство (MPPT, current 100mA, Vin 1V, Vout 3.3V)
  * ADP5091, ADP5092 current 150mA
  * SPV1050 current 200mA ???
  * Bq25570 https://www.lab4iot.com/2019/07/29/energy-harvesting-tutorial-with-the-ti-bq25570-part-1/ current 110mA

* Драйвер двигателя (3V, PHASE/ENABLE, sleep)
  * TMC2300
  * DRV8834, DRV8835, DRV8836
  * STSPIN240

* Аккумулятор LiR1654 
* Микроконтроллер STM32L031F6x (ATSAML10D16A)
* Датчик температуры инфракрасный GY-906 MLX90614Bxx MLX90614Dxx i2c 2.5mA (6uA sleep)  от 2.6В до 3.6В

BM612
* Компас QMC5883L Напряжение питания: 2.16V To 3.6V 2.6mA (3uA standby) i2c 400kHz
* Гироскоп/акселерометр
  * MPU6050 Напряжение питания: 3.3В ???
  * ADXL345 Напряжение питания: от 2 до 3.6В 40uA (0.1uA standby) https://robot-kit.ru/article/Accelerometer-Arduino-ADXL345/ i2c 400kHz

* GPS GP02 Напряжение питания: от 2.7 до 3.6 В 25-100mA (20uA sleep, 8uA standby)
  * ATGM336H UART
* Gps amplifier max2659elt
* Антенна ANCG11G57SAA160
* EEPROM M24256 i2c 400kHz