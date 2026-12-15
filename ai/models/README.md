# Модель

Файли моделей у Git не додаються: модель завантажують командою нижче, а варіант int8 створює `python ai/quantize.py`.

| Поле | Значення |
|---|---|
| Модель | SSD-MobileNet v1, виявлення об'єктів, навчена на COCO |
| Файл | `ssd_mobilenet_v1_12.onnx`, 29,5 МБ |
| Джерело | репозиторій `onnx/models`, каталог `validated/vision/object_detection_segmentation/ssd-mobilenetv1/model` |
| Ліцензія | MIT |
| SHA-256 | `b8fba5e404077d4048d27fcd1667e85e27e192eb9bf51e696c46a3acd7d21058` |
| Версія набору операторів | opset 12 |
| Вхід | `inputs`: uint8, 1 × H × W × 3, RGB; у `detect.py` кадр зменшено до 300 × 300 |
| Виходи | `detection_boxes` — рамки (y0, x0, y1, x1, частки кадру); `detection_classes` — класи COCO; `detection_scores` — упевненість; `num_detections` — кількість виявлень |
| Клас, який використовуємо | 1 — людина (person); поріг упевненості 0,3 |

Завантаження й перевірка контрольної суми (з кореня репозиторію):

```
ZOO=https://github.com/onnx/models/raw/main/validated/vision
DIR=object_detection_segmentation/ssd-mobilenetv1/model
curl -L -o ai/models/ssd_mobilenet_v1_12.onnx $ZOO/$DIR/ssd_mobilenet_v1_12.onnx
python -c "import hashlib, sys; print(hashlib.sha256(open(sys.argv[1], 'rb').read()).hexdigest())" ai/models/ssd_mobilenet_v1_12.onnx
```
