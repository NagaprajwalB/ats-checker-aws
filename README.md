# ATS Resume Scanner

This is a Streamlit web application for an Applicant Tracking System (ATS) Resume Scanner. It allows users to upload a PDF resume and a job description, and then provides various analyses based on the uploaded documents.

## ATS Resume Scanner Features

- **Upload PDF Resume**: Users can upload their resume in PDF format.
- **Input Job Description**: Users can input the job description in a text area.
- **Tell Me About the Resume**: Provides an evaluation of the candidate's profile against the job description, highlighting strengths and weaknesses.
- **Get Keywords**: Identifies specific skills and keywords necessary for the resume to have maximum impact, provided in JSON format.
- **Percentage Match**: Evaluates the percentage match of the resume with the job description, along with keywords missing and final thoughts.

## Installation
1. AWS EC2 Setup [ Free-tier ]
```
Launch instance 
-> Name - myfirstvm
-> OS image - Ubuntu 
-> Instance type - t3.micro
-> Key pair not required
-> Networking - allow SSH, HTTPS, HTTP
-> Storage - 8 GB 
```

2. Connect -> EC2 instant Connect -> Connect 

3. Update & Install Python and pip to the latest version

```
sudo apt update && sudo apt install python3 python3-pip python3-venv -y
sudo apt install poppler-utils -y   
```

3. Download Code into EC2 Machine 
```
git clone https://github.com/NagaprajwalB/ats-checker-aws.git
```
```
cd ats-checker-aws
```

4. Set Up a Virtual Environment
```
 python3 -m venv venv
 source venv/bin/activate
```
5.  Install Project Dependencies
```
pip install --upgrade pip
pip install -r requirements.txt
pip install google-generativeai
```
6. Connect AWS ATS application with GCP Gemini AI 
* [ Get api key from the GCP ]

```
mkdir -p .streamlit
vi .streamlit/secrets.toml
GOOGLE_API_KEY = "your-api-key-here" 
```

7. Run the Streamlit App
```
streamlit run app.py --server.port 8501 --server.enableCORS false
```

## Usage
* Open <public-IP>:8501
* Input the job description in the text area provided.
* Upload the PDF resume using the "Upload your resume(PDF)..." button.
* Click on the desired action buttons to perform various analyses.

