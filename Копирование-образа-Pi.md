## Шаг 1. GParted
Для установки используйте:
```
sudo apt install gparted
```

Запуск либо через Главное меню, либо:
```
sudo gparted
```

***

В первую очередь необходимо уменьшить размер раздела. Выберите sd-карту в меню, отмеченном красным на этом скриншоте, и запомните ее имя:

![](https://raw.githubusercontent.com/bart02/CPC/master/wiki_resources/pi_img_copy/gparted_menu.png)

Затем выберите самый большой раздел, щелкните правой кнопкой мыши на этом разделе и выберите `Resize/Move`.
Если `Resize/Move` недоступна, попробуйте щелкнуть правой кнопкой мыши на этом разделе, затем выберите `Unmount` и повторите `Resize/Move`.

![](https://raw.githubusercontent.com/bart02/CPC/master/wiki_resources/pi_img_copy/gparted_resize.png)

Выбираем чуть больше (на 300-500 мб) чем `Minimum size` запоминаем `New size` и подтверждаем.

## Шаг 2. DD
В терминале выполняем команду, в `count` указываем `((число из New size + 10) / 4)` с отбрасыванием дробной части, в `if` - раздел из первого шага, в `of` - путь и имя образа.
```
sudo dd if=/dev/sdd of=image_name.img bs=4M count=7000
```
Образ будет создан по указанному пути.

## Дисклеймер
**ВОЗМОЖНА ПОТЕРЯ ДАННЫХ!** Всё, что вы делаете, делаете на свой страх и риск! Автор и переводчик данного руководства не несет ответственности за последствия

_Оригинал: http://www.knight-of-pi.org/how-to-shrink-raspberry-pi-sd-card-images-with-gparted-and-dd/_  
_Перевод: [@bart02](https://github.com/bart02)_