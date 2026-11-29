# SDR

Практики по SDR на двух ADALM-Pluto. Сейчас сделан передатчик: биты, BPSK/QPSK, upsampling, свёртка, отправка. Принятое пишется в файл, есть окно на ImGui с созвездием в реальном времени.

Отчёты лежат в doc/sdr_reports.

## Сборка

Нужны SoapySDR с модулем PlutoSDR и SDL2, ImGui и ImPlot скачаются сами.

```bash
mkdir build && cd build
cmake ..
make
```



## Запуск

```bash
./main tx usb:1.2.5 qpsk
./main rx usb:1.3.5 qpsk
./ui
python3 ../src/plot_rx.py qpsk
```
