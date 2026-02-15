# System Design – Street Vendor Demand Forecaster

## 1. System Architecture

The system follows a cloud-based AI architecture deployed on AWS.

User (Vendor)
     ↓
Frontend Web App (React)
     ↓
Backend API (Node.js / FastAPI)
     ↓
AI Prediction Engine
     ↓
Database + External APIs

## 2. Major Components

### 2.1 Frontend
- Vendor login/signup
- Sales data upload
- Dashboard with forecast results
- Graph visualization

### 2.2 Backend
- REST API endpoints
- Data validation
- Feature engineering
- Model execution trigger

### 2.3 AI Prediction Engine

Model Type:
- Time Series Forecasting Model

Inputs:
- Historical sales
- Weather forecast
- Festival calendar
- Local event data
- Market price trends

Output:
- Predicted demand per product
- Quantity recommendation
- Suggested pricing

### 2.4 Database

Stores:
- Vendor profile
- Product list
- Historical sales
- Forecast results

Possible Databases:
- AWS RDS
- DynamoDB

### 2.5 External Integrations

- Weather API (OpenWeatherMap)
- Indian Festival dataset
- Local event scraping or manual dataset

## 3. Data Flow

1. Vendor logs in
2. Uploads or enters past sales data
3. System fetches:
   - Weather forecast
   - Festival/event information
4. Backend processes data
5. AI model predicts next-day demand
6. Dashboard displays:
   - What to stock
   - How much
   - Suggested price

## 4. Scalability Design

- AWS auto-scaling
- Microservice-ready backend
- Model served via API
- Serverless option using AWS Lambda

## 5. Security

- JWT authentication
- Encrypted API calls (HTTPS)
- Secure database access
- Role-based access control

## 6. Future Enhancements

- WhatsApp-based forecast alerts
- Voice input for rural vendors
- Multilingual support (Hindi, Tamil, etc.)
- Integration with UPI transaction data
- Real-time wholesaler price comparison
- Mobile app version

## 7. Innovation for Bharat

- Designed for small retailers
- Low-bandwidth optimization
- India-specific festival awareness
- Affordable AI access
- Focused on grassroots commerce
