# 📱 QR Code Generator

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/QR%20Code-000000?style=for-the-badge&logo=qrcode&logoColor=white" />
  <img src="https://img.shields.io/badge/Utility-FF6B6B?style=for-the-badge" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" />
</p>

---

## 📋 Overview

**QR Code Generator** is a Python utility project using the `qrcode` library to generate QR codes from any data (text, URLs, binary, symbols). Supports extensive customization with version control (size), error correction levels (L, M, Q, H), box size, and border width, demonstrating flexible QR code creation and encoding.

**Perfect for:** Learning QR code generation, batch QR creation, data encoding, project integration.

---

## ✨ Key Features

- 🎯 **Flexible Data Input**
  - Text encoding
  - URL conversion
  - Binary data
  - Custom symbols

- ⚙️ **Advanced Customization**
  - Version control (size)
  - Error correction levels
  - Custom box size
  - Border width adjustment

- 📊 **Multiple Output Formats**
  - PNG image format
  - SVG vector format
  - ASCII representation
  - Custom styling

- 🚀 **High Performance**
  - Fast generation
  - Batch processing
  - Memory efficient
  - Scalable

- 💾 **Easy Integration**
  - Simple API
  - Command-line interface
  - Python library usage
  - Automation ready

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| **Language** | Python 3.8+ |
| **QR Library** | qrcode |
| **Image Processing** | Pillow (PIL) |
| **File Formats** | PNG, SVG, ASCII |

---

## 📋 Requirements

```bash
pip install qrcode[pil] pillow
```

---

## 🚀 Quick Start

### 1. **Clone Repository**
```bash
git clone https://github.com/ShubhamK-0904/QR-Generator.git
cd QR-Generator
```

### 2. **Install Dependencies**
```bash
pip install qrcode[pil] pillow
```

### 3. **Generate QR Code**
```bash
python qr_generator.py
```

---

## 💻 Usage Examples

### **1. Basic QR Code Generation**
```python
import qrcode

# Create QR code
qr = qrcode.QRCode(
    version=1,
    error_correction=qrcode.constants.ERROR_CORRECT_L,
    box_size=10,
    border=4,
)
qr.add_data('https://github.com/ShubhamK-0904')
qr.make(fit=True)

# Create image
img = qr.make_image(fill_color="black", back_color="white")
img.save("qr_code.png")
```

### **2. Advanced Customization**
```python
import qrcode

qr = qrcode.QRCode(
    version=5,                              # Larger version
    error_correction=qrcode.constants.ERROR_CORRECT_H,  # High correction
    box_size=15,                            # Larger boxes
    border=2,                               # Smaller border
)
qr.add_data('Complex data with error correction')
qr.make(fit=True)
img = qr.make_image(fill_color="darkblue", back_color="lightgray")
img.save("advanced_qr.png")
```

### **3. Batch QR Generation**
```python
import qrcode

data_list = [
    'https://example.com/1',
    'https://example.com/2',
    'https://example.com/3'
]

for i, data in enumerate(data_list):
    qr = qrcode.QRCode()
    qr.add_data(data)
    qr.make(fit=True)
    img = qr.make_image()
    img.save(f"qr_code_{i}.png")
```

### **4. ASCII QR Code**
```python
import qrcode

qr = qrcode.QRCode()
qr.add_data('Text QR Code')
qr.make()
qr.print_ascii(invert=True)
```

### **5. SVG Format**
```python
import qrcode
from qrcode.image import svg

factory = svg.SvgPathImage
qr = qrcode.QRCode(image_factory=factory)
qr.add_data('SVG QR Code')
qr.make(fit=True)
img = qr.make_image()
img.save("qr_code.svg")
```

---

## 🎯 Error Correction Levels

| Level | Correction Capacity | Use Case |
|-------|-------------------|----------|
| **L** | 7% | Basic use cases |
| **M** | 15% | General purpose |
| **Q** | 25% | Harsh environments |
| **H** | 30% | High reliability needed |

---

## 📊 QR Code Versions

| Version | Module Count | Data Capacity |
|---------|-------------|----------------|
| **1** | 21×21 | ~41 bytes |
| **5** | 37×37 | ~154 bytes |
| **10** | 57×57 | ~364 bytes |
| **40** | 177×177 | ~2953 bytes |

---

## 🔄 Complete Workflow

```
Input Data
    ↓
QR Code Object Creation
    ↓
Add Data to QR Code
    ↓
Make QR Code
    ↓
Customize Appearance
    ↓
Generate Image (PNG/SVG)
    ↓
Save Output
```

---

## 🎨 Customization Options

### **Version (Size)**
```python
qr = qrcode.QRCode(version=1)  # Auto: 1-40
```

### **Error Correction**
```python
ERROR_CORRECT_L    # 7% correction
ERROR_CORRECT_M    # 15% correction
ERROR_CORRECT_Q    # 25% correction
ERROR_CORRECT_H    # 30% correction
```

### **Box Size**
```python
qr = qrcode.QRCode(box_size=10)  # Pixel per module
```

### **Border**
```python
qr = qrcode.QRCode(border=4)  # Quiet zone size
```

### **Colors**
```python
img = qr.make_image(fill_color="black", back_color="white")
```

---

## 📋 Real-World Applications

✅ **E-commerce:** Product tracking and inventory management  
✅ **Marketing:** Campaign tracking and analytics  
✅ **Events:** Ticket generation and check-in systems  
✅ **WiFi:** Network credential sharing  
✅ **Payments:** Mobile payment integration  
✅ **Documentation:** Document reference linking  
✅ **Automation:** Workflow integration  

---

## 💡 Advanced Features

### **Dynamic QR Codes**
```python
def generate_url_qr(url, filename):
    qr = qrcode.QRCode(error_correction=qrcode.constants.ERROR_CORRECT_H)
    qr.add_data(url)
    qr.make(fit=True)
    img = qr.make_image()
    img.save(filename)

generate_url_qr('https://github.com', 'github_qr.png')
```

### **Batch Processing**
```python
import os

def batch_generate(data_dict, output_dir='qr_codes'):
    os.makedirs(output_dir, exist_ok=True)
    for name, data in data_dict.items():
        qr = qrcode.QRCode()
        qr.add_data(data)
        qr.make(fit=True)
        img = qr.make_image()
        img.save(f"{output_dir}/{name}.png")
```

---

## 🎓 Learning Outcomes

Master these concepts:
- ✅ QR code encoding standards
- ✅ Error correction mechanisms
- ✅ Python file I/O operations
- ✅ Image processing with Pillow
- ✅ Batch automation
- ✅ Data encoding techniques

---

## 📊 Project Stats

| Metric | Value |
|--------|-------|
| **Supported Formats** | PNG, SVG, ASCII |
| **Versions** | 1-40 |
| **Error Correction Levels** | 4 |
| **Max Data Capacity** | 2953 bytes |

---

## 🚀 Future Enhancements

- [ ] GUI application (Tkinter/PyQt)
- [ ] Logo embedding in QR codes
- [ ] Animated QR codes
- [ ] Web interface
- [ ] Database integration
- [ ] API endpoint creation
- [ ] Cloud storage integration
- [ ] Real-time generation service

---

## 🤝 Contributing

Contributions welcome!
1. Fork repository
2. Create feature branch
3. Add improvements
4. Submit pull request

---

## 📝 License

MIT License - see LICENSE file

---

## 👨‍💻 Author

**Shubham Kadam**
- GitHub: [@ShubhamK-0904](https://github.com/ShubhamK-0904)
- LinkedIn: [Shubham Kadam](https://www.linkedin.com/in/shubham-kadam-b8856031a/)
- Email: shubham85kadam@gmail.com

---

<p align="center">
  <strong>⭐ If you found this helpful, give it a star! ⭐</strong>
</p>

<p align="center">
  Made with ❤️ by Shubham Kadam | Last Updated: May 2026
</p>
