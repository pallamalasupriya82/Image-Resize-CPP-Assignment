# Image Resizing Assignment

This project compares OpenCV's native resizing functions against custom C++ implementations for Nearest Neighbor, Bilinear, and Bicubic interpolation.

## Prerequisites
- Linux Environment (Ubuntu)
- G++ Compiler
- OpenCV 4.x

## How to Compile
Run the following command in the terminal:
g++ main.cpp -o resize_app `pkg-config --cflags --libs opencv4`

## How to Run
1. Ensure the image "G178_2-1080.BMP" is in the same folder.
2. Run the executable:
./resize_app

## Results
The program prints the time taken for 1000 iterations of each method to the console and saves the resized images in the current directory.
