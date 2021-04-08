## Ссылки на решения

https://github.com/lbeaucourt/Object-detection - для Ярослава с линуком, но без превьюшки
https://github.com/facebookresearch/detectron2 - по кайфу от facebook
https://github.com/tensorflow/models/tree/master/research/object_detection - от tensorflow, туториал - 
(https://colab.research.google.com/github/tensorflow/models/blob/master/research/object_detection/colab_tutorials/object_detection_tutorial.ipynb)
https://github.com/OlafenwaMoses/ImageAI - imageAI (https://stackabuse.com/object-detection-with-imageai-in-python/)
https://github.com/fritzlabs/fritz-models/tree/master/object_detection - fritz AI
https://github.com/HRNet/HRNet-Object-Detection - без примера, но hypernet хороший

## Troubleshooting 

### Facebookresearch

1) Проблема Надо со всего репозитория файлы искать по поиску
Решение: https://colab.research.google.com/drive/16jcaJoc6bCFAQ96jDe2HwtXj7BMD_-m5 готовое API быстро и без выноса мозгов

### Формат для детекции

Изображения с любыми названиями, в папке train <br> В ней же должен лежать json файл, где для каждого названия файла будет описан полигон (пример в assets/facebook_test)