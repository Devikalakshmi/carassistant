# 🚗 Car Assistant – AI-Powered Car Manual Chatbot

Car Assistant is an AI-powered chatbot that helps users quickly find information from car user manuals. Instead of manually searching through lengthy PDF documents, users can simply ask questions and receive relevant answers using natural language.

The application uses **Google Gemini API** to refine and generate responses based on information retrieved from the selected car's user manual.

## ✨ Features

- **Multiple Car Brands:** Supports different car manufacturers, including Maruti Suzuki, Jaguar, Kia, Volvo, and Hyundai.
- **Car Model Selection:** Allows users to select a specific car model.
- **Fuel Type Selection:** Organizes manuals based on available fuel variants such as Petrol, Diesel, and CNG.
- **AI-Powered Question Answering:** Uses Google Gemini API to provide clear and relevant answers to user queries.
- **PDF Manual Search:** Extracts and searches information from car user manuals using PyMuPDF.
- **Relevant Image Extraction:** Retrieves relevant diagrams and images from PDF manuals based on user queries.
- **Spelling Correction:** Uses Google Gemini to correct spelling errors in user queries.
- **Chat History:** Maintains conversation history during the session.
- **Download Chat:** Allows users to download their conversations as Word documents.

## 🛠️ Technologies Used

- **Python** – Core programming language.
- **Streamlit** – Web application interface.
- **Google Gemini API** – AI-powered spelling correction and response refinement.
- **PyMuPDF (fitz)** – PDF text and image extraction.
- **NLTK** – Text tokenization and stemming.
- **Scikit-learn** – TF-IDF vectorization and cosine similarity for relevant information retrieval.
- **python-docx** – Exporting chat conversations into Word documents.
- **Pillow (PIL)** – Image processing and resizing.
- **Cryptography (Fernet)** – Secure storage and retrieval of the API key.

## 📂 Project Structure

```text
CAR-ASSISTANT/
│
├── car/
│   └── Maruthi/
│       └── MARUTHI/
│           ├── ALTO K10/
│           │   ├── CNG/
│           │   │   └── ALTO_K10_CNG.pdf
│           │   └── PETROL/
│           │       └── ALTO-K10.pdf
│           │
│           ├── ALTO-800/
│           ├── BALENO/
│           ├── BREZZA/
│           ├── CELERIO/
│           ├── CIAZ/
│           ├── DZIRE/
│           ├── EECO/
│           ├── ERTIGA/
│           ├── FRONX/
│           ├── GRAND-VITARA/
│           ├── SWIFT/
│           └── ...
│
├── chatbot.py
├── encrypted_api_key.txt
└── secret.key
```

*The above shows a simplified representation of the repository structure. Other car brands and models follow a similar folder organization.*

Each car model has separate subfolders for its available fuel variants. The corresponding PDF user manuals are stored inside these folders.

## ⚙️ How It Works

1. **Select Car Brand:** Choose the manufacturer from the available options.
2. **Select Car Model:** Choose the specific car model.
3. **Select Fuel Type:** Select the appropriate fuel variant.
4. **Ask a Question:** Enter a topic or question related to the selected car.
5. **Text Retrieval:** The application extracts information from the corresponding PDF manuals and uses TF-IDF and cosine similarity to identify relevant content.
6. **AI Response:** Google Gemini processes and refines the retrieved information to generate a relevant response.
7. **View Results:** Relevant text and associated diagrams or images are displayed in the chat interface.
8. **Download Conversation:** Export the conversation as a Word document if needed.

## 🚀 Installation and Setup

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd CAR-ASSISTANT
```

### 2. Install Dependencies

```bash
pip install streamlit pymupdf nltk pillow google-generativeai cryptography streamlit-chat python-docx scikit-learn
```

### 3. Configure Google Gemini API

The application uses an encrypted API key.

Place the following files in the project root directory, alongside `chatbot.py`:

- `secret.key`
- `encrypted_api_key.txt`

These files are required by the application's API key loading function. Generate them locally using your own Google Gemini API key.

**Important:** Never upload your actual API key, `secret.key`, or `encrypted_api_key.txt` to a public GitHub repository.

### 4. Run the Application

```bash
streamlit run chatbot.py
```

The application will open in your browser.

## 🔮 Future Improvements

- Expand support for additional car manufacturers and models.
- Improve document retrieval accuracy.
- Add support for more document formats.
- Enhance conversational context and follow-up question handling.
- Improve the user interface and overall chatbot experience.

## 👩‍💻 Project Overview

**Car Assistant** aims to simplify access to car-related information by combining document retrieval techniques with generative AI, making vehicle manuals easier to search, understand, and use.

