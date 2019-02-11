# Linux-debug
1. Установка qemu на host систему.

  Установка qemu:

  `sudo apt install qemu`

2. Создание моста на хост системе(Мосту будет автоматически выдан ipv6 адресс):

  `sudo apt install bridge-utils`

  `sudo ip link add br0 type bridge`

  `sudo ifconfig br0 up`
  
3. Установка ОС виртуальной машины.

  Скачиваем iso-файл дистрибутива Linux. В нашем случае ubuntu.

  Создаем образ для файловой системы.

  `qemu-img create ubuntu.img 10g`

  Запускаем qemu для установки ОС.

  `qemu-system-x86_64 -hda ubuntu.img -boot d -cdrom ~/Загрузки/ubuntu.iso -m 1024`

  Устанавливаем, а затем можно выключить виртуальную машину и запускать командой:

  'qemu-system-x86_64 -hda ubuntu.img -m 1024 -enable-kvm -cpu host'

  Qemu настроит интернет соединение сам. Теперь установим bcc. (Флаги ядра для bcc установлены в дистрибутивах ubuntu по умолчанию)

  Подробные инструкции для разных дистрибутивов:
  https://github.com/iovisor/bcc/blob/master/INSTALL.md#older-instructions

  Устанавливаем git и скачиваем репозиторий.

4.Так как такая система занимает много места в качестве второй системы возьмем Debian jessie.

 Скачиваем и конфигурируем ядро.

`wget https://cdn.kernel.org/pub/linux/kernel/v4.x/linux-4.20.4.tar.xz`

 `tar xf linux-4.20.4.tar.xz`

 Приступим к конфигурауии ядра:

  `make defconfig`

  `make kvmconfig`

  Собираем его.

  `make -j 4`

4. Создание образа файловой системы для инициализации.

  `mkinitramfs -o init.img`

5. Создание корневой файловой системы.

  `mkdir rootfs`

  `qemu-img create -f raw rootfs.img 3g`

  `sudo mkfs.ext3 rootfs.img`

  `sudo mount -o loop rootfs.img rootfs`

  `sudo debootstrap --arch amd64 jessie rootfs`

  `sudo umount rootfs`

  `sudo qemu-system-x86_64 -kernel ./linux-4.19.10/arch/x86_64/boot/bzImage -enable-kvm -cpu host -nographic -append "console=ttyS0 root=/dev/sda rw single" -initrd ./init.img -m 1024 -drive file=./rootfs.img,index=0,media=disk,format=raw`

  `dhclient enp0s3`

  `apt install git`

  И клонируем этот репозиторий.

6. Запускаем виртуальную машину.

Генерируем случайный mac для виртуальных машин (они должны отличаться):

  `printf 'DE:AD:BE:EF:%02X:%02X\n' $((RANDOM%256)) $((RANDOM%256))`

Запускаем qemu:

  Первая виртуальная машина:

  `sudo qemu-system-x86_64 -kernel ./linux-4.19.10/arch/x86_64/boot/bzImage -enable-kvm -cpu host -nographic -append "console=ttyS0 root=/dev/sda rw single" -initrd ./init.img -m 1024 -drive file=./rootfs.img,index=0,media=disk,format=raw -device e1000,netdev=net0,mac=(вставляем сгенерированный mac) -netdev tap,id=net0,script=./qemu-ifup.sh`
(скрипт из данного репозитория)

После запуска системы настраиваем сеть:

  `dhclient enp0s3` (может зависнуть так как пытается делать ping)

Вторая:
  
  'qemu-system-x86_64 -hda ubuntu.img -m 1024 -enable-kvm -cpu host -device e1000,netdev=net0,mac=(вставляем сгенерированный mac) -netdev tap,id=net0,script=./qemu-ifup.sh'

Теперь host система и все гостевые системы, запущенный таким образом на компьютере, находятся в одной локальной сети и могут обмениваться пакетами по протоколу IpV6.

После перезагрузки host системы мост необходимо заново создавать.

7. Файлы для фильтра пакетов находятся в папке IPv6Filter. Чтобы запустить фильтр необходимо ввести следующую команду:

`sudo python IPv6Filter.py`

По умолчанию фильтр подключается к интерфейсу eth0. Если необходимо фильтровать пакеты на ином интерфейсе, то его можно задать с использованием параметра -i. Например, для ситуации, когда необходимо фильтровать трафик, проходящий по созданному выше мосту:

`sudo python IPv6Filter.py -i br0`

Информация о пакетах, прошедших проверку сохраняется в файл "log.txt" в символьном виде и в файл "log_bin.txt" в виде побайтовых значений.

Продвинутый фильтр сохраняет в разные лог-файлы пакеты, содержащие разные ключевые слова(в примере это слова "delete", "make", "send"). Также в отдельный файл записываются пакеты, не подошедшие по критериям. Данный фильтр находится в папке IPv6FilterAdvanced и работает аналогично стандартному.

Для проверки, на первой машине с установленным Debian jessie компилируем packetSender.c(перед компиляция в этом файле необходимо поменять адрес SEVADDR на адрес получателя, который можно узнать на второй виртуальной машине).
На второй запускаем фильтр, подключая к основному интерфейсу -i enp0s3, затем на первой запускаем скомпилированную программу и указываем номер операции 0,1,2.

0 - команда "send"

1 - команда "delete"

2 - команда "make"

Результаты можно видеть в файлах.