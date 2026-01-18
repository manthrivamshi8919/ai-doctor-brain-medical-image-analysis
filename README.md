# AI Doctor Brain 🧠

AI Doctor Brain is a Streamlit-based application that leverages artificial intelligence to analyze medical images and provide diagnostic insights. The application uses the GROQ API with a specialized medical imaging model to interpret various types of medical scans.

## Features

- **Medical Image Analysis**: Upload and analyze various medical images such as MRIs, X-rays, CT scans, and more
- **AI-Powered Diagnostics**: Utilizes advanced AI models for medical image interpretation
- **Secure API Integration**: Uses GROQ API for processing with secure API key handling
- **User-Friendly Interface**: Clean and intuitive Streamlit-based UI

## Prerequisites

- Python 3.7 or higher
- Access to the GROQ API (requires API key)

## Installation

1. Clone or download this repository to your local machine
2. Navigate to the project directory
3. Create a virtual environment (recommended):
   ```bash
   python -m venv myenv
   ```
4. Activate the virtual environment:
   - On Windows:
     ```bash
     myenv\Scripts\activate
     ```
   - On macOS/Linux:
     ```bash
     source myenv/bin/activate
     ```
5. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

1. Obtain a GROQ API key from [GROQ](https://console.groq.com/)
2. Run the application:
   ```bash
   streamlit run ai_doctor_brain.py
   ```
3. Enter your GROQ API key in the designated field
4. Upload a medical image (JPG, JPEG, or PNG format)
5. Type your diagnostic question in the text area
6. Click "Analyze" to receive AI-generated insights

## How It Works

The application works by:

1. Encoding the uploaded medical image in base64 format
2. Sending the image along with your question to the GROQ API
3. Using the "meta-llama/llama-4-scout-17b-16e-instruct" model for analysis
4. Displaying the AI-generated response with diagnostic insights

## Important Note

⚠️ **Disclaimer**: This application is for educational and research purposes only. The AI-generated responses should not be used as a substitute for professional medical advice, diagnosis, or treatment. Always consult qualified healthcare providers for medical concerns.

## Dependencies

- [Streamlit](https://streamlit.io/) - Framework for creating web applications
- [GROQ](https://groq.com/) - API for AI model inference

## License

This project is open source and available under the MIT License.