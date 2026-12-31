<img width="850" height="550" alt="гамарчик" src="https://github.com/user-attachments/assets/922825e2-70ea-4e11-8683-ebdb320aee96" />

# Анализ статьи "Нормы термической реакции ключевых метаболических ферментов отражают различия в физиологических и поведенческих адаптациях близкородственных видов бокоплавов"

## В данном репозитории представлен анализ статьи https://doi.org/10.1038/s41598-021-83748-2 «Реакция байкальских (и прибайкальских) амфипод на постепенное повышение температуры (LT1024 / B24h)», а именно реакция *Gammarus lacustris*

### Введение

Таксономическое разнообразие фауны Байкала исключительно велико. Окружающая пресноводная фауна в основном представлена видами бокоплавов с широкими пределами экологической толерантности, высокой фенотипической пластичностью и обширным распространением. Типичным представителем этой фауны является пресноводный бокоплав *Gammarus lacustris Sars*, 1863, ареал которого охватывает почти всю северную часть земного шара, а также Южную Европу и Центральную Азию.

Температура — самый важный абиотический фактор для жизни животных, поскольку она влияет на молекулярную динамику и скорость биохимических реакций. *Gammarus lacustris* - очень универсальный вид, который можно встретить в глубоких и мелководных озерах и реках с медленным течением в Голарктике, где наблюдаются большие сезонные колебания температуры.

<img width="3000" height="2000" alt="гаммарус 2" src="https://github.com/user-attachments/assets/9f476481-141a-4865-bbfc-6023f3682b3e" /> *Gammarus lacustris*. Источник: (https://rscf.ru/upload/iblock/cf4/cf4e460a6b7b256c1a9244c9b3e90ef4.jpeg)

### Ход работы 

Данное задание проводится для освоения профессиональных навыков работы в программе PuTTY.
Для подключения к удалённому серверу необходимо правильно настроить параметры. В поле «Host Name» вводим имя сервера, указываем нужный номер порта (Port) и выбираем тип подключения (Connection type) - SSH.  Чтобы не вводить данные для подключения повторно, их можно сохранить. Для сохранения сессий (Saved Session) вводим любое имя и нажимаем кнопку «Save». При следующем использовании приложения выбираем сохраненное имя и нажимаем «Load».

<img width="606" height="545" alt="Снимок экрана (208)" src="https://github.com/user-attachments/assets/e5fbfd9a-1e95-458b-aafe-84cea90fdaf9" />

Чтобы скачать данные, используем следующую команду: 
```
nano accessions.txt
```
```
SRR8205943
SRR8205944
SRR8205945
SRR8205946
SRR8206019
SRR8206020
SRR8206021
```
Далее вводим ещё одну команду и нажимаем Enter:
```
for acc in $(cat accessions.txt); do fasterq-dump -A --threads 2 --progress "$acc"; done
```
На этом этапе оставляем данные загружаться, переходим в программу **RStudio**

Качество данных из выбранной статьи можно проверить с помощью следующего скрипта:

```
library(openxlsx)
test_table <- read.xlsx("Test_table_3.xlsx")
hist(test_table$`COX.activity.(U.mg.(FW)-1)`)
hist(test_table$`CS.activity.(U.mg.(FW)-1)`)
```
<img width="931" height="593" alt="гистограмма" src="https://github.com/user-attachments/assets/e900e738-f1ac-4721-8e37-b8a0a66ab5f1" />

<img width="928" height="588" alt="гистограмма 2" src="https://github.com/user-attachments/assets/61e17082-6421-4441-84fe-eed91d9c26d1" />

```
mean(test_table$`COX.activity.(U.mg.(FW)-1)`, na.rm=TRUE)
median(test_table$`COX.activity.(U.mg.(FW)-1)`, na.rm=TRUE)
mean(test_table$`CS.activity.(U.mg.(FW)-1)`, na.rm=TRUE)
median(test_table$`CS.activity.(U.mg.(FW)-1)`, na.rm=TRUE)
mean(test_table$`LDH.activity.(U.mg.(FW)-1)`, na.rm=TRUE)
median(test_table$`LDH.activity.(U.mg.(FW)-1)`, na.rm=TRUE)
mean(test_table$`PK.activity.(U.mg.(FW)-1`, na.rm=TRUE)
median(test_table$`PK.activity.(U.mg.(FW)-1`, na.rm=TRUE)
mean(test_table$`GDH.activity.(U.mg.(FW)-1)`, na.rm=TRUE)
median(test_table$`GDH.activity.(U.mg.(FW)-1)`, na.rm=TRUE)
mean(test_table$`HADH.activity.(U.mg.(FW)-1)`, na.rm=TRUE)
median(test_table$`HADH.activity.(U.mg.(FW)-1)`, na.rm=TRUE)

shapiro.test(test_table$`COX.activity.(U.mg.(FW)-1)`)
wilcox.test(test_table$`COX.activity.(U.mg.(FW)-1)`)

shapiro.test(test_table$`CS.activity.(U.mg.(FW)-1)`)
wilcox.test(test_table$`CS.activity.(U.mg.(FW)-1)`)
```

<img width="667" height="508" alt="результаты" src="https://github.com/user-attachments/assets/abdf2067-1dc1-48c2-835a-3b533e27ac15" />

<img width="576" height="288" alt="шапиро" src="https://github.com/user-attachments/assets/3e04912f-bba8-4754-b952-326628b39556" />

<img width="575" height="294" alt="шапиро 2" src="https://github.com/user-attachments/assets/d99f5e31-4e3b-464b-b477-daa4fd1369cd" />

### Построение графиков в программе **RStudio** 

Для построения графиков использовался данный скрипт:

```
library(openxlsx)
library(ggplot2)
library(ggpubr)

Jakob <- read.xlsx("Test_table_3.xlsx")

ggplot(Jakob,
       aes(x = factor(`Incubation.temperature.(°C)`),
           y = `COX.activity.(U.mg.(FW)-1)`)) +
  geom_boxplot() +
  geom_pwc(method = "wilcox_test",
           label = "{p.adj}, {p.adj.signif}",
           p.adjust.method = "holm",
           ref.group = 1)

Jakob <- read.xlsx("Test_table_3.xlsx")
y_col <- "COX.activity.(U.mg.(FW)-1)"

if (!y_col %in% names(Jakob)) {
  y_alt <- gsub("/", ".", y_col, fixed = TRUE)
  if (y_alt %in% names(Jakob)) {
    message("Столбец найден как: ", y_alt)
    y_col <- y_alt
  } else {
    stop("Столбец '", y_col, "' не найден. Доступные столбцы:\n",
         paste(names(Jakob), collapse = ", "))
  }
}

Jakob$Temp <- factor(Jakob$`Incubation.temperature.(°C)`)

my_colors <- c("#6d50bc", "#d95f02", "#3faca1", "#e7298a")

p <- ggplot(Jakob,
            aes(x = Temp,
                y = .data[[y_col]],
                fill = Temp)) +        
  geom_boxplot(width = 0.6,
               alpha = 0.75,
               outlier.shape = NA,
               color = "black",          
               linewidth = 0.5) +
  geom_jitter(width = 0.12,
              alpha = 0.65,
              size = 2.2,
              color = "black",          
              show.legend = FALSE) +
  stat_summary(fun = mean,
               geom = "point",
               shape = 16,
               size = 3,
               color = "red",
               show.legend = FALSE) +
  geom_pwc(method = "wilcox_test",
           label = "{p.adj}, {p.adj.signif}",
           p.adjust.method = "holm",
           ref.group = 1) +
  scale_fill_manual(values = my_colors) + 
  labs(title = paste0("Распределение показателя: ", y_col),
       subtitle = "Точки — отдельные наблюдения; красный круг — среднее",
       x = "Incubation temperature, °C",
       y = y_col) +
  theme_bw(base_size = 14) +
  theme(
    panel.grid.major.x = element_blank(),
    panel.grid.minor = element_blank(),
    legend.position = "none",
    plot.title = element_text(face = "bold", hjust = 0.5),
    plot.subtitle = element_text(hjust = 0.5),
    axis.title = element_text(face = "bold"),
    axis.text = element_text(color = "black")
  )
print(p)
```
В результате, мы получаем такие графики:

<img width="941" height="888" alt="плот 1" src="https://github.com/user-attachments/assets/a21ed385-5aa2-497c-bb8b-c618e850c5bb" />

**Распределение показателя: COX.activity.(U.mg.(FW)-1)**; **Ось Y** - COX.activity.(U.mg.(FW)-1); **Ось X** - Incubation temperature, °C.
**6 °C**: компактная группа (малый IQR), но есть одно низкое значение ≈ 1.42, которое тянет среднее вниз (среднее < медианы).
**12.4 °C**: умеренный разброс, распределение близко к симметричному (среднее ≈ медиана).
**18.8 °C**: разброс больше; есть точка ≈ 5.76 выше основной массы, среднее немного выше медианы.
**23.6 °C**: наибольший разброс и самые высокие значения (до ≈ 12.4); среднее (≈ 7.6) выше медианы (≈ 6.9) — распределение скошено вправо.
Активность COX демонстрирует выраженный положительный тренд с температурой инкубации: медианные значения возрастают с ≈3.1 U·mg⁻¹ при 6 °C до ≈6.9 U·mg⁻¹ при 23.6 °C. Наиболее резкое увеличение происходит между 18.8 и 23.6 °C. Попарные сравнения показывают статистически значимое отличие от группы 6 °C только при 23.6 °C (p.adj ≈ 0.013), тогда как для 18.8 °C результат пограничный (p.adj ≈ 0.061).


<img width="1038" height="890" alt="плот 2" src="https://github.com/user-attachments/assets/61fff3fa-619e-4bbb-abf1-781404b45520" />

**Распределение показателя: LDH.activity.(U.mg.(FW)-1)**; **Ось Y** - LDH.activity.(U.mg.(FW)-1); **Ось X** - Incubation temperature, °C.
**6 °C**: компактная группа, одно низкое значение ≈ 9.38; среднее (12.7) немного ниже медианы.
**12.4 °C**: умеренный разброс, распределение почти симметричное (среднее ≈ медиана ≈ 15.3).
**18.8 °C**: наибольший разброс — от 10.06 до 31.74; есть выраженный выброс внизу (≈ 10.1), который тянет среднее вниз относительно медианы. Это самая «шумная» группа.
**23.6 °C**: высокие значения и относительно компактный ящик (≈ 35–43), разброс меньше, чем при 18.8 °C; среднее ≈ медиана ≈ 39.2.
Активность LDH демонстрирует выраженный положительный температурно-зависимый тренд: медианные значения возрастают с ≈14.2 U·mg⁻¹ при 6 °C до ≈39.2 U·mg⁻¹ при 23.6 °C (почти в 2.8 раза). В отличие от COX, статистически значимое повышение относительно 6 °C выявлено уже при 18.8 °C (Wilcoxon, Holm, p.adj ≈ 0.044, *) и усиливается при 23.6 °C (p.adj ≈ 0.0065, **). Различие при 12.4 °C не значимо (p.adj ≈ 0.31). Зависимость имеет нелинейный характер с ускорением роста при высоких температурах.

<img width="1036" height="890" alt="плот 3" src="https://github.com/user-attachments/assets/75ecfda2-38a3-4401-8330-1adde3461c40" />

**Распределение показателя: PK.activity.(U.mg.(FW)-1)**; **Ось Y** - PK.activity.(U.mg.(FW)-1); **Ось X** - Incubation temperature, °C.
**6 °C**: очень низкие и компактные значения (≈ 0.66–3.01); среднее (≈ 1.8) ниже медианы (≈ 2.5) из-за низкого значения 0.66.
**12.4 °C**: наибольший разброс — от 5.40 до 13.28; ящик широкий, среднее (9.7) ниже медианы (10.7). Есть значения 12.47 и 13.28, растягивающие верх.
**18.8 °C**: разброс умеренный, но есть высокий выброс ≈ 19.14, который поднимает среднее (11.8) чуть выше медианы (11.5).
**23.6 °C**: самая компактная группа среди высоких температур (ящик ≈ 17.3–19.0), одно высокое значение ≈ 22.68; среднее ≈ медиане ≈ 18.6.
Активность PK демонстрирует выраженный положительный температурно-зависимый тренд ступенчатого характера: медианные значения возрастают с ≈2.5 U·mg⁻¹ при 6 °C до ≈18.6 U·mg⁻¹ при 23.6 °C (более чем в 7 раз). Уже при 12.4 °C отличие от 6 °C высоко значимо (Wilcoxon, Holm, p.adj ≈ 0.0043, **), как и при 18.8 °C (p.adj ≈ 0.0035, **) и 23.6 °C (p.adj ≈ 0.0043, **). Между 12.4 и 18.8 °C наблюдается плато (медианы 10.7 и 11.5), после которого следует второй подъём к 23.6 °C. Среди всех ферментов PK раньше всех и наиболее устойчиво реагирует на повышение температуры инкубации.

### Выравнивание чтений на референс: рачки, Eve.

К моменту завершения работы с графиками, необходимые данные, скорее всего, уже загрузились и можно сделать выравнивание данной последовательности на удалённом сервере в программе PuTTY. Для этого понадобится следующий скрипт:

```
# download reference / скачиваем референс
wget https://ftp.ncbi.nlm.nih.gov/geo/series/GSE129nnn/GSE129069/suppl/GSE129069_GlaBCdTP1_ani.fasta.gz
gunzip GSE129069_GlaBCdTP1_ani.fasta.gz
# export path to program / прописываем путь к программе
export PATH=$PATH:/media/secondary/apps/trinityrnaseq-v2.14.0/util/
## prepare reference for salmon
align_and_estimate_abundance.pl --transcripts GSE129069_GlaBCdTP1_ani.fasta --est_method salmon
--trinity_mode --prep_reference
# download samples file / скачиваем таблицу образцов
wget https://raw.githubusercontent.com/drozdovapb/Reproducible_research/refs/heads/main/Data/Gla_samples.txt
## map with salmon / выравнивание с помощью salmon
align_and_estimate_abundance.pl --transcripts GSE129069_GlaBCdTP1_ani.fasta --seqType fq
--samples_file Gla_samples.txt --est_method salmon --trinity_mode --output_dir . --thread_count 2
--SS_lib_type FR
```




