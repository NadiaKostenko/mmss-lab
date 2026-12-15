# mmss-lab

Комплексна робота з дисципліни «Архітектури мультимедійних та смартсистем» (лабораторні роботи 1–4).

## Система

Система аналізу потоку відвідувачів читальної зали університетської бібліотеки. Камери й лічильник проходів визначають, скільки людей у залі; результат показується на табло біля входу, у панелі чергового бібліотекаря та на мобільній сторінці для студентів. Відео обробляється на периферійному вузлі в залі й не записується.

Предметна область — № 6 «Аналіз потоку відвідувачів у приміщенні» (модальності: відео, лічильники проходів).

Підсумковий архітектурний опис — `docs/architecture.md`.

## Структура

- `docs/requirements.md` — призначення, класифікація, зацікавлені сторони, реєстр даних, функційні й нефункційні вимоги, бюджет затримки, архітектурні подання (ЛР 1)
- `docs/quality-scenarios.md` — сценарії атрибутів якості (ЛР 1)
- `docs/diagrams/` — контекстне, компонентне подання та подання розгортання (`.mmd` і `.svg`)
- `docs/adr/` — записи архітектурних рішень 0001–0007
- `pipeline/`, `docs/pipeline.md` — конвеєр оброблення відео (ЛР 2)
- `stream/`, `docs/qoe.md` — адаптивне потокове передавання HLS і QoE (ЛР 2)
- `smart/`, `docs/telemetry.md`, `docs/deployment.md` — канал телеметрії й розгортання edge–cloud (ЛР 3)
- `ai/`, `docs/inference.md` — модель виявлення людей і варіанти її розміщення (ЛР 4)
- `results/` — результати вимірювань
- `docs/architecture.md` — підсумковий архітектурний опис (ЛР 4)

## Встановлення

Потрібні Python 3.12 або новіший, FFmpeg, Docker і Git Bash (у Windows). З кореня репозиторію:

```
python -m venv .venv
source .venv/Scripts/activate        # macOS і Linux: source .venv/bin/activate
pip install -r pipeline/requirements.txt -r ai/requirements.txt
```

Відео `data/source.mp4` і файли моделей у Git не додаються. Звідки взято відео, описано в `docs/pipeline.md`; модель завантажують і квантують так (джерело й SHA-256 — у `ai/models/README.md`):

```
ZOO=https://github.com/onnx/models/raw/main/validated/vision
DIR=object_detection_segmentation/ssd-mobilenetv1/model
curl -L -o ai/models/ssd_mobilenet_v1_12.onnx $ZOO/$DIR/ssd_mobilenet_v1_12.onnx
python ai/quantize.py
```

## Запуск складників

Конвеєр відео з моделлю (еталон `data/reference.mkv` з рамками; конвеєр перезаписує `results/encoding.csv`):

```
python ai/detect.py
python pipeline/pipeline.py
```

Потік HLS і плеєр (http://localhost:8000/player.html):

```
bash stream/package.sh hls
python -m http.server 8000 -d stream
```

Канал телеметрії edge–cloud:

```
COMPOSE_FILE=smart/docker-compose.yml docker compose up -d
COMPOSE_FILE=smart/docker-compose.yml docker compose exec -T collector python stats.py
COMPOSE_FILE=smart/docker-compose.yml docker compose down
```

Вимірювання моделі:

```
python ai/bench.py edge float32
python ai/accuracy.py
python ai/summary.py
```

## Як переглянути діаграми

- Готові зображення: відкрийте `docs/diagrams/*.svg` у браузері або на GitHub.
- Вихідний код: вставте вміст файлу `.mmd` на https://mermaid.live.
