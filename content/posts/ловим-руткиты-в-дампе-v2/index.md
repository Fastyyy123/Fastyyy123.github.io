---
title: "ловим руткиты в дампе v2"
date: 2026-05-16T22:40:38+0300
description: ""
---


После того как [мы рассмотрели лиинуксовый руткит](https://t.me/Fastyyy_bio/213). Рассмотрим виндовый руткит. Один из популярных это Stuxnet. Есть дам памяти 
Посмотрим процессы с помощью pslist (фото 1)
![](ловим-руткиты-в-дампе-v2.png)

Но если помнить о том что я писал раньше, руткиты скрывают свои процессы. Плагин pslist работает путем обхода двусвязного списка структуры EPROCESS. psscan использует метод сканирование тегов пула. В ядре объекты (включая процессы) выделяются в специальных областях памяти - пулах. Каждое выделение в пуле предваряется заголовком `_POOL_HEADER`.

используем psxview. Вроде никаких процессов не скрыто. Но можем заметить что есть 3 процесса lsass.exe, что вызывает подозрение (фото 2)
![](ловим-руткиты-в-дампе-v2-1.png)

рассмотрим их родителей (pstree) (фото 3)
![](ловим-руткиты-в-дампе-v2-3.png)

- Процесс с PID 1928 имеет родителя 668 (services.exe)
- Процесс с PID 868 имеет родителя 668 (services.exe)
- Процесс с PID 680 имеет родителя 624 (winlogon.exe)

В Windows XP должен быть только один экземпляр lsass.exe, родитель которого - процесс Winlogon.exe. Дерево процессов показывает, что оба новых экземпляра Lsass.exe были созданы процессом Services.exe, что уже говорит нам о том что они вредоносные.

dlllist подтверждает что lsass.exe не настоящие. (библиотек у процесса pid=868 банально меньше чем в легитимном процессе pid=680) (фото 4)

![](x-ловим-руткиты-в-дампе-v2-1.png)

Склоним все yara рулы с https://github.com/Yara-Rules/rules и объединим в один
пробуем 
```bash
volatility -f stuxnet.vmem --profile=WinXPSP3x86 yarascan -y malware_rules.yar
```
вылезает ошибка
```
File "/home/fASTYYY/volatility/volatility/plugins/malware/malfind.py", line 114, in scan
    for moffset, _name, _value in match.strings:
TypeError: 'yara.StringMatch' object is not iterable
```

как оказывается трабл был в 114 строке `volatility/plugins/malware/malfind.py` https://github.com/volatilityfoundation/volatility/blob/328a178edeecaf8d2abf96618ecfcb14a7b0c860/volatility/plugins/malware/malfind.py#L114. Предполагалось, что `match.strings` возвращает кортеж `(offset, name, value)`, но более Начиная с версии 4.3.0 в библиотеке yara-python поле `.strings`возвращают объекты `yara.StringMatch` (https://github.com/VirusTotal/yara-python/releases/tag/v4.3.0). Фикс использует `string_match.instances` (https://yara.readthedocs.io/en/v4.3.0/yarapython.html#yara.StringMatch.instances), а затем получает `instance.offset` (https://yara.readthedocs.io/en/v4.3.0/yarapython.html?highlight=stringmatch%20instances#yara.StringMatchInstance.offset) из каждого экземпляра match.
```bash
└─➤ diff malfind.py ~/volatility/volatility/plugins/malware/malfind.py
114,116c114,118
<                         for moffset, _name, _value in match.strings:
<                             if moffset < constants.SCAN_BLOCKSIZE:
<                                 yield match, moffset + i
---
>                         for string_match in match.strings:
>                             for instance in string_match.instances:
>                                 moffset = instance.offset
>                                 if moffset < constants.SCAN_BLOCKSIZE:
>                                     yield match, moffset + i

```

Сразу же видны детекты (фото 5) того самого руткита. В общей сложности сработало 88 правил. 
![](ловим-руткиты-в-дампе-v2-2.png)

Можем использовать плагин malfind и найти некоторые исполняемые страницы загруженные в оперативку и подтвердить находки с помощью `ldrmodules`, который проверяет процесс на наличие скрытых/не связанных dll путем сравнения списков PEB (InLoad, InInit, InMem) и отображенных VAD. Флаг False означает, что модуль не связан с этим списком и, возможно, скрывается вредонос. 

Пока писал пост нашел тут статью на хабре как раз про анализ этого дампа. 
Бесфайловое ВПО и методы детектирования в ОС Windows https://habr.com/ru/articles/755344/. Там интересно рассказывается про Process Hollowing (замена памяти легитимного процесса на вредоносный код), которые применяется в руткит stuxnet и про Process Doppelganging (внедрение кода через NTFS-транзакции). 

Для hollow процессов кстати есть отдельный плагин https://github.com/monnappa22/HollowFind/

также в ходе написания поста я опирался на https://mnin.blogspot.com/2011/06/examining-stuxnets-footprint-in-memory.html здесь очень подробно разобран этот дамп, найдено 18 артефактов для Stuxnet (ашалеть!). 


