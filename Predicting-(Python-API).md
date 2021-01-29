# Prediction

First you need to create a predictor object giving an existing model.

## Load
The predictor must be created once but can then be used for multiple predictions.

### Single Model
```python
from calamari_ocr.ocr.predict.predictor import Predictor, PredictorParams
predictor = Predictor.from_checkpoint(
    predictor_params=PredictorParams(),
    checkpoint='PATH_TO_THE_MODEL_WITHOUT_EXT')
```
### Multiple models
```python
from calamari_ocr.ocr.predict.predictor import MultiPredictor, PredictorParams
predictor = MultiPredictor.from_paths(
    checkpoints=['CKPT1', 'CKPT2', ...],
    predictor_params=PredictorParams())
```

Then, you can apply the `predictor` to any data.

### Single model predictor

```python
for sample in predictor.predict_raw(raw_image_generator):
    inputs, prediction, meta = sample.inputs, sample.outputs, sample.meta
    # prediction is usually what you are looking for
```

### Multi model predictor

```python
for sample in predictor.predict_raw(raw_image_generator):
    inputs, (results, prediction), meta = sample.inputs, sample.outputs, sample.meta
    # prediction (the voted result) is usually what you are looking for
```

## Image passing of `predict_raw`
The `raw_image_generator` is an arbitrary generator for `np.arrays` (images), e.g.:
* Single `image`: `for sample in predictor.predict_raw([image]):`
* List of images `list_of_images`: `for sample in predictor.predict_raw([list_of_images]):`
* but also any generator function.

## The `Prediction` object
Each `prediction` holds a full [prediction object](https://github.com/Calamari-OCR/calamari/blob/2a45c8052805a354d2afb266b4892db27c9332b0/calamari_ocr/proto/calamari.proto#L248) which holds the actual outcome (`prediction.sentence`) but also the single character positions and probabilities (`prediction.positions`).