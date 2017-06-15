Решил разобраться раз и навсегда, как определять архитектуру (`i386`/`x86_64`/etc) в bash-скриптах. И вот что я выяснил.
Если вкратце, то 
* **Hardware platform** (`uname -i`) --- битность ОС. 32 или 64 бита.
* **Machine hardware** (`uname -m`) --- битность материнской платы, на которую ставится процессор.
* **Processor type** (`uname -p`) --- битность процессора (набор поддерживаемых инструкций).

При этом,
* битность процессора должна совпадать с битностью материнской платы;
* 32-битную ОС можно запускать на 64-битном процессоре. Обратно - нельзя!

---

* [Difference between “machine hardware”, “processor type” and “hardware platform”](https://unix.stackexchange.com/questions/47020/difference-between-machine-hardware-processor-type-and-hardware-platform/47022)