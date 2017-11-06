# Майнинг в пуле через I2P
Для того чтобы майнить в пуле http://pool.gostcoin.i2p/ необходимо использовать **I2Pd** с настроенным
клиентским туннелем.

## I2Pd
1. Скачайте со [страницы релизов](https://github.com/PurpleI2P/i2pd/releases/latest) **I2Pd** архив 
`i2pd_X.X.X_*bit*_mingw.zip`, где `*bit*` - разрядность вашей системы

>x64 - win64<br/>
>x32 - win32

2. Распакуйте скачанный архив в любую папку и переместите содежимое папки contrib на уровень выше (рядом с i2pd.exe)
```cmd
 Содержимое папки i2pd_2.15.0_win64_mingw
23.12.2016  04:01    <DIR>          certificates
19.07.2017  00:27             5 050 i2pd.conf
12.10.2017  14:08         5 378 560 i2pd.exe
12.10.2017  13:55               101 README.txt
24.04.2017  00:50               600 tunnels.conf
```
3. Откройте в текстовом редакторе (рекомендуется [Notepad++](https://notepad-plus-plus.org/)) файл `tunnels.conf` и
добавьте в него клиентский туннель до пула:
```ini
[POOL]
type = client
address = 127.0.0.1
port = 3333
destination = m4f4k3eeaj7otbc254ccj7d5hivguqgnohwelkibr4ddk43qhywa.b32.i2p
destinationport = 3002
signaturetype = 9  // gost!
keys = gostcoin-pool.dat
```
4. Сохраните изменения. Запустите **I2Pd**.

_Чтобы проверить корректность настройки туннеля, вы можете открыть вебконсоль I2Pd на странице [I2P Tunnels](http://127.0.0.1:7070/?page=i2p_tunnels), и проверить наличие туннеля с именем POOL:_
```
POOL ⇐ xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx.b32.i2p
```

## CCMiner
Для майнинга на видеокартах NVidia требуется **ccminer**.

1. Скачайте [последний релиз](https://github.com/GOSTSec/ccminer/releases/latest) или [легковесный релиз](https://github.com/GOSTSec/ccminer-gostd-lite/releases/latest) майнера. Распакуйте архив в любую папку.

* Настройка полного майнера:

2. Откройте в текстовом редакторе файл `gost-pool-i2p.cmd`.
3. Измените параметры `intensity` и `address` под свои:
```batch
REM 2. set optimal intesity for you
set intesity=15
REM 3. replace here address to your GST address, like GJTPVtheb3QpAAdFo9BEdjrW7M8PSZw5BN
set address=GJTPVtheb3QpAAdFo9BEdjrW7M8PSZw5BN
```
4. Сохраните изменения и запустите `gost-pool-i2p.cmd`

* Настройка легковесного майнера:

2. Переименуйте заготовку `ccminer-pool-i2p.conf` в `ccminer.conf`

3. Откройте файл `ccminer.conf` в текстовом редакторе.
4. Измените параметры _intensity_ и _user_ под свои
```json
{
	"_comment1" : "Pool webpage is http://pool.gostcoin.i2p/",

	"algo" : "gostd",
	"_comment2" : "// интенсивность (8-25)",
	"intensity": 16,

	"url"  : "stratum+tcp://127.0.0.1:3333",
	"_comment3" : "// адрес кошелька",
	"user" : "GJTPVtheb3QpAAdFo9BEdjrW7M8PSZw5BN"
}
```
5. Сохраните изменения и запустите ccminer.exe

При корректных настройках клиентского туннеля и параметров майнера вы увидите следующие строчки в окне:
```
[date time] Starting on stratum+tcp://127.0.0.1:3333
[date time] 1 miner thread started, using 'gostd' algorithm.
[date time] Stratum difficulty set to 0.005
```

## SGMiner
Для майнинга на видеокартах AMD или других, работающих на OpenCL, требуется **sgminer**.

1. Скачайте [последний релиз](https://github.com/GOSTSec/sgminer/releases/latest) майнера. Распакуйте архив в любую папку.

2. Откройте файл `sgminer.conf` в текстовом редакторе.

3. Измените параметры _intensity_ и _user_ под свои
```json
{
  "pools": [
    {
      "url": "stratum+tcp://127.0.0.1:3333",
      "user": "GJTPVtheb3QpAAdFo9BEdjrW7M8PSZw5BN",  // адрес кошелька
      "pass": "x"
    }
  ],
  "algorithm": "gostcoin-mod",
  "device": "all",
  "intensity": "16"  // интенсивность
}
```
4. Сохраните изменения и запустите sgminer.exe

Пример вывода главного окна майнера после инициализации:
![sgminer](https://user-images.githubusercontent.com/7023612/31912503-c88aabea-b84c-11e7-9040-8112605aaac7.png)