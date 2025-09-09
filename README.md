# 🛡️ Simple Image Encryption Tool using Pixel Manipulation

## ✅ Project Description

This is a **simple image encryption and decryption tool** built in
Python using the **Pillow library**.\
The tool allows users to securely encrypt and decrypt images by
performing basic pixel manipulation operations like applying an XOR
operation with a secret key.

## ⚡ Features

-   Symmetric encryption and decryption using pixel-level manipulation.
-   Simple XOR-based encryption method.
-   Automatically generates:
    -   Encrypted image (`encrypted.png`).
    -   Decrypted image (`decrypted.png`).
-   Works with any `.png` image file.
-   Easy to use: Just provide an input image and a key.

## ✅ How It Works

1.  Each pixel's RGB values are XOR-ed with a secret key (integer
    between 0--255).
2.  The same function works for both encryption and decryption (due to
    XOR symmetry).
3.  Input and output images are saved in the same directory.

## ✅ Prerequisites

-   Python 3.x\
-   Pillow Library

``` bash
pip install pillow
```

## 🚀 Usage

1.  Place your input image in the same folder (e.g., `image_input.png`).
2.  Edit the key in the script or use an interactive version.
3.  Run the script:

``` bash
python task2.py
```

4.  Outputs generated:
    -   `encrypted.png` → Encrypted version of the image.
    -   `decrypted.png` → Decrypted back to the original image.

## 🎯 Purpose

This project is mainly for educational purposes --- to demonstrate basic
concepts of image encryption using simple mathematical operations.

## 📂 Example Folder Structure

    .
    ├── task2.py
    ├── image_input.png
    ├── encrypted.png
    ├── decrypted.png

## 📄 License

MIT License
