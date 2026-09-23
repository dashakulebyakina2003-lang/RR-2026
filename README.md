# RR-2026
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
