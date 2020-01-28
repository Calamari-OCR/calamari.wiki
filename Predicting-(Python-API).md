# Prediction

First you need to create a predictor object giving an existing model
```python
from calamari_ocr.ocr import Predictor, create_dataset, DataSetType, DataSetMode

# Load (only once)
predictor = Predictor('PATH_TO_THE_MODEL_WITHOUT_EXT')
```

Then, you can apply the `predictor` to any data. Depending on you data format you have several options:

### Raw data (`np.array`)
If you want to predict only a few raw images in one pass (< 100)
```python
for prediction in predictor.predict_raw([raw_image]):
    pass
```

If you have a huge data set (> 100)
```python
from calamari_ocr.ocr import DataSetType, DataSetMode

data = create_dataset(
  DataSetType.RAW,  # if you already have np.arrays or DataSetType.File to load from the filesystem
  DataSetMode.PREDICT,
  images=raw_images_or_paths_to_images,
)
for prediction, sample in predictor.predict_dataset(data):
    pass
```
### File data (e.g. PageXML, Line Images, Abbyy, ...)
You must create and predict a data set:
```python
from calamari_ocr.ocr import DataSetType, DataSetMode

data = create_dataset(
  DataSetType.FILE,  # DataSetType.PAGEXML, ... depending on your data
  DataSetMode.PREDICT,
  images=paths_to_images,
)
for prediction, sample in predictor.predict_dataset(data):
    pass
```

## The `Prediction` object
Each `prediction` holds a full [prediction object](https://github.com/Calamari-OCR/calamari/blob/2a45c8052805a354d2afb266b4892db27c9332b0/calamari_ocr/proto/calamari.proto#L248) which holds the actual outcome (`prediction.sentence`) but also the single character positions and probabilities (`prediction.positions`).