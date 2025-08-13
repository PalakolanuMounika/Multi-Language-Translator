# Multi-Language Translator with Text-to-Speech

## 📌 Overview
This is a **Multi-Language Translation and Text-to-Speech Web App** built using **Python** and **Streamlit**.  
It allows users to translate text into 50+ languages, listen to the translated audio, and download it as an MP3 file.

---

## 🚀 Features
- Translate text into multiple languages instantly.
- Play the translated text using Google Text-to-Speech.
- Download the audio file in MP3 format.
- Simple and interactive UI with Streamlit.

---

## 🛠 Tech Stack
- **Python 3**
- **Streamlit** – Web app framework
- **Pandas** – Data handling
- **mtranslate** – Language translation
- **gTTS** – Google Text-to-Speech
- **Base64 & OS** – File handling for downloads

---

## 📂 Project Structure
```
Multi-Language-Translator/
│
├── language.csv            # Supported languages
├── app.py                   # Main Streamlit app
├── requirements.txt         # Python dependencies
└── README.md                # Project documentation
```

---

## ⚙️ Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/multi-language-translator-streamlit.git
   cd multi-language-translator-streamlit
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run the app:
   ```bash
   streamlit run app.py
   ```

---

## 📦 Requirements
Create a **requirements.txt** file with:
```
streamlit
pandas
mtranslate
gtts
```

---

## 🎯 Usage
1. Enter the text you want to translate.
2. Select the target language.
3. View the translated text.
4. Play the audio or download the MP3 file.

---

## 📸 Screenshots
*(Add your app screenshots here)*

---

## 🤝 Contributing
Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.

---

## 📄 License
This project is licensed under the MIT License.
