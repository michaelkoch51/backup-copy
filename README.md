# Домашнее задание к занятию 3 «Резервное копирование»  
Студент: Кочнев М.С.  
ОС: Ubuntu 24.04 LTS (Mac os M1 virtuabox)  

# Задание 1: Зеркальная копия с хэш-суммами и исключением скрытых файлов  
Команда:  
```bash
rsync -avc --delete --exclude='.*' /home/michael/ /tmp/backup/
```
![Задание 1](https://github.com/user-attachments/assets/0e45bf65-0548-405a-9508-06d5002aa8b8)  


# Задание 2: Настройка регулярного бэкапа через скрипт и cron  
1. Содержимое скрипта ~/backup.sh:  
```bash
#!/bin/bash
rsync -a --delete /home/michael/ /tmp/backup/
if [ $? -eq 0 ]; then
    logger "Backup successful"
else
    logger "Backup failed"
fi
```
[Скрипт](https://github.com/michaelkoch51/configs/blob/main/backup.sh)  
2. Настройка планировщика cron:  
Для выполнения задания в crontab -e была добавлена следующая запись (запуск ежедневно в 03:00):  
```cron
0 3 * * * /home/michael/backup.sh
```
![Задание 2](https://github.com/user-attachments/assets/2f4affc7-e3fb-4801-bbca-7162a5eee8a6)  


3. Проверка работы и системных логов:  
Факт успешного выполнения скрипта фиксируется в системном журнале. Проверка выполнена командой:
bash  
sudo grep "Backup" /var/log/syslog | tail -n 5
![Успешно](https://github.com/user-attachments/assets/0e45bf65-0548-405a-9508-06d5002aa8b8)  
