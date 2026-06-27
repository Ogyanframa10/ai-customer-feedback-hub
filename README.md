#  AI Customer Feedback Hub

A serverless, AI-powered customer feedback application built on AWS. Customers submit feedback through a web form, Amazon Comprehend analyzes sentiment and entities, and an admin dashboard visualizes the insights in real-time.

##  Live Demo

- **Feedback Form:** [https://cloudwithgodwin-capstone-form-godwin.s3.us-east-1.amazonaws.com/index.html]
- **Admin Dashboard:** [https://cloudwithgodwin-capstone-form-godwin.s3.us-east-1.amazonaws.com/dashboard.html]

## 🏗️ Architecture
## 🛠️ AWS Services Used

| Service | Purpose |
|---------|---------|
| **Amazon S3** | Hosts the static frontend (form + dashboard) |
| **API Gateway** | HTTP endpoints for POST /feedback and GET /stats |
| **AWS Lambda** | Serverless compute (Python 3.12) |
| **Amazon Comprehend** | AI sentiment analysis & entity extraction |
| **Amazon DynamoDB** | NoSQL database for storing feedback |
| **IAM** | Role-based permissions for Lambda |

## ✨ Features

- ✅ Real-time sentiment analysis (POSITIVE, NEGATIVE, NEUTRAL, MIXED)
- ✅ Named entity recognition (people, places, organizations)
- ✅ Interactive Chart.js dashboard with doughnut visualization
- ✅ Fully serverless — scales automatically, costs ~$0 at low traffic
- ✅ Responsive dark-mode UI with personal branding

## ‍💻 Author

**Aaron Nii Nai Nai**  
Cloud Engineer & GRC Cybersecurity

## 📄 License

MIT
