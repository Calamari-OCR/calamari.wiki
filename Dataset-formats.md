# Supported Dataset formats

**Important: Using a dot (.) in filenames is only allowed in the file name extensions!**

## Plain files (default)
Files provided as single images of a line (e. g. png or jpg). The ground truth is provided as plain text files in UTF-8 encoding using the same base name as the corresponding image and `.gt.txt` as extension.

Example:
```
+ train
  - 0001.png
  - 0001.gt.txt
  - 0002.png
  - 0002.gt.txt
  - ...
+ test
  - 1001.png
  - 1001.gt.txt
  - 1002.png
  - 1002.gt.txt
  - ...
```
Call
```
calamari-train --files train/*.png
calamari-predict --files test/*.png
```

## Page XML files
Use `--dataset PAGE` to switch mode.
Provide page images as `--files` and the corresponding `xml`-files as `--text_files`

Example structure:
```
+ train
  - 0001.png
  - 0001.xml
  - 0002.png
  - 0002.xml
  - ...
+ test
  - 1001.png
  - 1001.xml
  - 1002.png
  - 1002.xml
  - ...
```
Call
```
calamari-train --files train/*.png --dataset PAGEXML
calamari-predict --files test/*.png --dataset PAGEXML
```

## Abbyy
Use `--dataset AABBYY` to switch mode.
Provide page images as `--files`, the corresponding `xml` files must end with `.abbyy.xml`.

Example structure:
```
+ train
  - 0001.png
  - 0001.abbyy.xml
  - 0002.png
  - 0002.abbyy.xml
  - ...
+ test
  - 1001.png
  - 1001.abbyy.xml
  - 1002.png
  - 1002.abbyy.xml
  - ...
```
Call
```
calamari-train --files train/*.png --dataset ABBYY
calamari-predict --files test/*.png --dataset ABBYY
```

## HDF5
Use `--dataset HDF5` to switch mode.

The content of a hd5-is:
* `images`: list of raw images
* `images_dims`: the shape of the images (numpy arrays)
* `codec`: integer mapping to decode the `transcriptions` (ASCII)
* `transcriptions`: list of encoded transcriptions using the codec

Call
```
calamari-train --files train.h5 --dataset HDF5
calamari-predict --files test.h5 --dataset HDF5
```

