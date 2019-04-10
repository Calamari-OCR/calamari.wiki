# Prediction

A full prediction object generated from the `Predictor` yields a lot of information, such as character probabilities or positions.
For a full overview see the protobuf data structure [here](https://github.com/Calamari-OCR/calamari/blob/8b5a8bedaeb5e8bc35878d7ae39430a5c285c9ec/calamari_ocr/proto/calamari.proto#L259).
To generate those data you can either
* pass the `--extended_prediction_data` parameter to `calamari-predict`, which will create `.json` files with the additional data written (note the huge probability matrix is not included by default), or
* call the predictor in custom python code (see below).

## Read extended prediction data
`.json` format (default):
* does not include the full prediction matrix
* human readable
```python
from google.protobuf import json_format
from calamari_ocr.proto import Predictions

with open(json_path, 'r') as f:
    predictions = json_format.Parse(f.read(), Predictions())
```
Binary `.pred` format (`--extended_prediction_data_format pred`):
* Includes the full prediction matrix
* binary format
```python
from calamari_ocr.proto import Predictions
predictions = Predictions()
with open(json_path, 'rb') as f:
    predictions.ParseFromString(f.read())
```

## Call the predictor in python

```python
from calamari_ocr.ocr import Predictor, create_dataset, DataSetType, DataSetMode

# Load (only once)
predictor = Predictor('PATH_TO_THE_MODEL_WITHOUT_EXT')

# Predict
data = create_dataset(
  DataSetType.RAW,  # if you already have np.arrays or DataSetType.File to load from the filesystem
  DataSetMode.PREDICT,
  images=[raw_image_or_path_to_image],
)
for prediction in predictor.predict_dataset(data):
    pass
```