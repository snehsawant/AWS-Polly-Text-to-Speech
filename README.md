# 🎙️ AWS Polly AI Voice Studio

A cloud-based Text-to-Speech application that converts written text into natural-sounding speech using **Amazon Polly** and AWS serverless services.

🌐 **Live Demo:** [Launch Polly AI Voice Studio](http://polly-text-to-speech-sneh-2026-bucket.s3-website-us-east-1.amazonaws.com)

📂 **GitHub Repository:** [AWS-Polly-Text-to-Speech](https://github.com/snehsawant/AWS-Polly-Text-to-Speech)

---

## 🚀 Project Overview

AWS Polly AI Voice Studio is a web-based application that allows users to enter text, select a voice and generate downloadable MP3 audio.

The application uses Amazon Polly for speech synthesis, AWS Lambda for backend processing, API Gateway for API communication and Amazon S3 for static website hosting.

## ✨ Key Features

- Text-to-Speech conversion.
- Multiple Amazon Polly voice options.
- MP3 audio generation.
- In-browser audio playback.
- Download generated audio files.
- Serverless backend architecture.
- Cloud-hosted web interface.
- AWS CloudWatch execution monitoring.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Amazon Polly | Speech synthesis |
| AWS Lambda | Backend processing |
| Amazon API Gateway | REST API endpoint |
| Amazon S3 | Static website hosting |
| AWS IAM | Access management |
| Amazon CloudWatch | Logs and monitoring |
| Python | Backend development |
| HTML, CSS, JavaScript | Frontend development |
| Boto3 | AWS SDK for Python |

## 🏗️ Architecture

```text
             USER
               |
               v
       Amazon S3 Website
               |
               v
       Amazon API Gateway
               |
               v
          AWS Lambda
               |
               v
         Amazon Polly
               |
               v
       Generated MP3 Audio
               |
               v
       Playback / Download
```

## ⚙️ How It Works

1. The user opens the web application hosted on Amazon S3.
2. The user enters text and selects a preferred voice.
3. The frontend sends a POST request to API Gateway.
4. API Gateway invokes the Lambda function.
5. Lambda calls Amazon Polly using Boto3.
6. Amazon Polly synthesizes the supplied text into MP3 audio.
7. Lambda returns the audio as Base64-encoded data.
8. JavaScript decodes the response and enables audio playback and downloading.

## 📂 Project Structure

```text
AWS-Polly-Text-to-Speech/
│
├── index.html
├── app.py
├── README.md
├── requirements.txt
├── .gitignore
├── .env.example
│
├── documentation/
│   └── Polly_Practical.md
│
└── examples/
    └── sample_text.txt
```

## 💻 Run Locally

Clone the repository:

```bash
git clone https://github.com/snehsawant/AWS-Polly-Text-to-Speech.git
```

Navigate to the project directory:

```bash
cd AWS-Polly-Text-to-Speech
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure AWS credentials securely using an appropriate IAM identity, then run the Streamlit application:

```bash
streamlit run app.py
```

**Note:** Local execution requires valid AWS permissions for Amazon Polly. The deployed web application uses its Lambda execution role instead of local AWS credentials.

## ☁️ AWS Deployment

The application was deployed using the AWS Management Console.

1. Create an IAM role with required Lambda and Polly permissions.
2. Create and configure an AWS Lambda function.
3. Integrate Lambda with an HTTP API in API Gateway.
4. Configure the POST `/synthesize` route.
5. Configure CORS for the S3 website origin.
6. Enable static website hosting on an S3 bucket.
7. Upload `index.html` and configure website access.
8. Monitor Lambda executions using CloudWatch.

**AWS Region:** US East (N. Virginia) – `us-east-1`

## 🔐 Security Considerations

- Never commit AWS access keys or secret credentials.
- Use IAM roles for Lambda permissions.
- Restrict S3 public access to required website assets only.
- Configure API Gateway CORS for trusted origins.
- Consider API authentication, throttling and usage limits before production use.
- Monitor usage and AWS billing to avoid unexpected costs.

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Building serverless cloud applications.
- Integrating AWS services.
- Deploying Python-based Lambda functions.
- Configuring API Gateway and CORS.
- Hosting static websites using Amazon S3.
- Implementing cloud-based speech synthesis.
- Monitoring serverless applications using CloudWatch.

## 🔮 Future Enhancements

- Add more language and voice options.
- Add speech speed and pitch controls using SSML.
- Implement user authentication.
- Add speech history and saved audio.
- Introduce request limits and improved error handling.
- Add CloudFront and HTTPS hosting.

## 👨‍💻 Author

**Sneh Sawant**

AI & Data Science Engineering Student | Cloud Computing | Python | AWS | AI/ML

GitHub: [@snehsawant](https://github.com/snehsawant)

---

⭐ If you find this project useful, consider giving the repository a star!

**Built with Amazon Web Services and Python.**
