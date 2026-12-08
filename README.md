# CompetitiveProgrammingFun

Competitive programming problems I've solved for fun, plus a few small tools I wrote along the way.

## What's inside

| Folder | Contents |
| --- | --- |
| `HackerRank/` | HackerRank solutions in C++ and Python (math problems and Fibonacci) |
| `Sinks/` | A Python pipe-network puzzle: builds a grid of pipe pieces from a text file and finds which sinks connect to the source |
| `ImageToText/` | A helper that turns a screenshot of a problem into text with OpenCV and Tesseract OCR, so sample input can be copied straight from an image |
| `MakeFile/` | A minimal C project built with a Makefile |
| `base.cpp` | My C++ starting template for new problems |

## Running

- C++: compile with any C++17 compiler, for example `g++ -O2 -std=c++17 main.cpp -o main`.
- Python: run the script with Python 3.10 or later.
- `ImageToText/`: needs `numpy`, `opencv-python`, `pytesseract` and a Tesseract install (see the comments at the top of `imageToTextParser.py`).
