# Лабораторная работа №3

Перед запуском ноутбука нужно скачать обученную модель:

**Ссылка на модель:** [Google Drive](https://drive.google.com/file/d/1VWSDKt7IFqbJOj1LhvS-JTKRVN0HY_nN/view?usp=sharing)

Скачанный файл нужно положить по пути:

```text
results/models/fasterrcnn_vehicle_best.pth
```
Если папок results/models нет, их нужно создать вручную.

После этого можно открыть и запустить:

main.ipynb
В ноутбуке стоит:

RUN_TRAINING = False
поэтому модель не обучается заново, а загружается из файла results/models/fasterrcnn_vehicle_best.pth.

Остальные файлы в results/ создаются автоматически при запуске ноутбука.