# RR-2026
Анализ статьи "Нормы термической реакции ключевых метаболических ферментов отражают различия в физиологических и поведенческих адаптациях близкородственных видов бокоплавов"
В данном репозитории представлен анализ статьи https://doi.org/10.1038/s41598-021-83748-2 «Реакция байкальских (и прибайкальских) амфипод на постепенное повышение температуры (LT1024 / B24h)», а именно реакция Gammarus lacustris
Создание репозитория по реакции Gammarus lacustris, данные которого взяты из данного источника: https://doi.org/10.1038/s41598-021-83748-2
Данное задание проводится для освоения профессиональных навыков работы в программе PuTTY
```
SRR8205943
SRR8205944
SRR8205945
SRR8205946
SRR8206019
SRR8206020
SRR8206021
```
```
#Ctrl+C
nano accessions.txt
#Ctrl+Shift+V или правая кнопка мыши, #Ctrl+X — выйти, #y — сохранить
for acc in $(cat accessions.txt); do fasterq-dump -A --threads 2 --progress "$acc"; done
```

07.10.2026
Освоение навыков по работе с языком программирования R, прочитали таблицу в R с помощью команды
пояснить sheet, startRow !!!!!!!!!!!!
Пояснить unqiue !!!!!!
Пояснить все hist !!!!!!!!!
```
library(openxlsx)
test_table <- read.xlsx("Jakob-etal_2021.xlsx", sheet = "Enzyme activity G. lacustris", startRow = 3)
unique(test_table$`Incubation.temperature.(°C)`)

hist(test_table$`COX.activity.(U.mg.(FW)-1)`)
hist(test_table$`CS.activity.(U.mg.(FW)-1)`)
hist(test_table$`GDH.activity.(U.mg.(FW)-1)`)
```
