# 📱 QR Code Generator (Python)

A simple and lightweight Python script to generate QR codes from text or URLs and save them as image files.

---

## 🚀 Features
- Generate QR codes from any text or URL  
- Save QR codes as image files  
- Customizable size and border  
- Easy to use and beginner-friendly  

---

## 🛠️ Requirements
Install the required dependency:

```bash
pip install qrcode[pil]
```

---

## 📂 Project Structure
```
qrcode-generator/
│── main.py
│── requirements.txt
│── README.md
```

---

## ▶️ How to Run

1. Clone the repository:
```bash
git clone https://github.com/your-username/qr-code-generator.git
```

2. Navigate to the project folder:
```bash
cd qr-code-generator
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Run the script:
```bash
python main.py
```

---

## 💻 Usage

After running the script, enter:
- **Text or URL** → the data you want to convert into QR  
- **Filename** → name of the output image  

Example:
```
Enter the text or Url : https://google.com
Enter the filename : myqr.png
```

✔ Your QR code will be saved as `myqr.png`

---

## 📸 Example Output
<img width="370" height="370" alt="garvit" src="https://github.com/user-attachments/assets/8e5b4d64-054c-4927-859a-f7f433f8a411" />


---

## ⚙️ Code Overview
- Uses `qrcode` library to generate QR codes  
- Uses `Pillow` for image processing  
- Custom QR configuration:
  - `box_size=10` → controls size  
  - `border=4` → controls margin  

---

## 📌 Future Improvements
- Add logo inside QR code  
- Custom colors and styles  
- GUI version using Tkinter  
- Batch QR generation  

---

## 🤝 Contributing
Feel free to fork this repo and submit pull requests!

---

## 📄 License
This project is open-source and available under the MIT License.
