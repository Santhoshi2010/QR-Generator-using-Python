# QR-Generator-using-Python
# 📱 Python QR Code Generator with Logo

A simple Python project that generates a **custom QR Code** and embeds a **logo at the center** using the `qrcode` and `Pillow` libraries. This project demonstrates how to create visually appealing QR codes while maintaining their scannability.

---

## ✨ Features

- Generate QR codes for any website, text, or URL.
- Add a custom logo at the center of the QR code.
- Automatically resize the logo.
- Center the logo on the QR code.
- Supports transparent (RGBA) logos.
- Saves the generated QR code as an image.

---

## 🛠️ Technologies Used

- Python 3.x
- qrcode
- Pillow (PIL)

---

## 📦 Installation

Install the required libraries:

```bash
pip install qrcode[pil]
```

or

```bash
pip install qrcode pillow
```

---

## 📂 Project Structure

```
QR-Code-Generator/
│
├── logo.png
├── qr_generator.py
├── qr_logo.png
├── README.md
```

---

## 🚀 How to Run

1. Install the required libraries.
2. Add your logo image (`logo.png`) to the project folder or provide the correct file path.
3. Update the URL inside the code.
4. Run the Python script.

```bash
python qr_generator.py
```

The generated QR code will be saved as:

```
qr_logo.png
```

---

## 💻 Example Code

```python
import qrcode
from PIL import Image

img = qrcode.make("https://google.com").convert("RGB")

logo = Image.open("logo.png").resize((60,60))

x = (img.width - logo.width) // 2
y = (img.height - logo.height) // 2

img.paste(logo, (x,y), mask=logo if logo.mode=="RGBA" else None)

img.save("qr_logo.png")
```

---

## 📖 How It Works

1. Generates a QR code from the provided URL.
2. Opens the logo image.
3. Resizes the logo.
4. Calculates the center position.
5. Places the logo at the center.
6. Saves the final QR code.

---

## 📸 Output

The program creates a QR code similar to this:

- ✅ QR Code
- ✅ Custom Logo in the Center
- ✅ Ready to Scan

---

## 🔮 Future Enhancements

- Generate colored QR codes.
- Add custom QR code styles.
- Create a graphical user interface (GUI).
- Accept user input for URLs.
- Generate QR codes in different formats (PNG, SVG).

---

## 👩‍💻 Author

**Santhoshi M**

🔗 GitHub: [https://github.com/Santhoshi2010](https://github.com/Santhoshi2010)
