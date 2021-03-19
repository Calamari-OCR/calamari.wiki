# Extended prediction data

A **full prediction** object generated from the `Predictor` yields a lot of information, such as **character probabilities** or **positions**.
For a full overview see the dataclass structure [here](https://github.com/Calamari-OCR/calamari/blob/master/calamari_ocr/ocr/predict/params.py#L34).
To generate those data you can either
* pass the `--extended_prediction_data` parameter to `calamari-predict` which will create `.json` files with the additional data written (note the huge probability matrix is not included by default), or
* call the predictor in custom python code see [Prediction](https://github.com/Calamari-OCR/calamari/wiki/Predicting-(Python-API)).
