# CSV to BMP image converter

A small C++ program that rebuilds an image from a text file. It reads the colour of every pixel from a CSV file and writes a 24-bit BMP, including the file headers and row padding, without any image library.

I wrote it to understand how an image is stored and how it could be sent as plain numbers.

## Input format

Each line of the CSV is one row of the image. Each value is one pixel, written as `R|G|B`:

```
255|0|0,0|255|0,0|0|255
```

Every row must have the same number of pixels. The maximum size is 1920 × 1080.

## Run it

```sh
g++ -o image_converter image.c++
./image_converter
```

The program reads `image_pixels.csv` and writes `output.bmp`. To use another file, change the name in `main()`. The other CSV files in this repository are test images.

## Limits

- It only converts CSV to BMP. It does not create the CSV from a photo.
- CSV files are much larger than the image, so this is an experiment and not a compression method.
