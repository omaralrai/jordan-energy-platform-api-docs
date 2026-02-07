# Jordan Energy Platform API Documentation

Official API documentation for the Jordan Energy Assistant Platform - an AI-powered energy consumption prediction and optimization service for Jordanian households.

## 🔗 Base URL

```
https://jordan-energy-platform.onrender.com
```

## 📋 API Overview

The Jordan Energy Platform provides machine learning-powered predictions for household energy consumption in Jordan. The API accepts household characteristics and returns accurate energy consumption predictions, comparisons with similar homes, and personalized recommendations.

**Model Capabilities:**
- Predict monthly/annual electricity consumption (kWh)
- Compare household usage with similar Jordanian homes
- Simulate energy-saving scenarios
- Calculate appliance-level costs
- Forecast seasonal consumption patterns
- Estimate solar panel ROI

## 🔐 Authentication

No authentication required. The API is publicly accessible with rate limiting.

---

## 📡 Endpoints

### 1. Health Check

**GET** `/health`

Check if the API is running.

**Response:**
```json
{
  "status": "healthy"
}
```

---

### 2. Neighborhood Comparison

**POST** `/api/neighborhood-comparison`

Compare your household's energy consumption with similar homes in your area.

**Request Body:**
```json
{
  "location": "Amman",
  "houseSize": 150,
  "residents": 4,
  "currentConsumption": 6000
}
```

**Parameters:**
- `location` (string): City/governorate in Jordan
- `houseSize` (number): House size in square meters
- `residents` (number): Number of residents
- `currentConsumption` (number): Current annual consumption in kWh

**Response:**
```json
{
  "yourConsumption": 6000,
  "averageConsumption": 5200,
  "percentile": 65,
  "comparison": "higher",
  "savingsPotential": 800,
  "similarHomes": 1247
}
```

---

### 3. Behavior Simulation

**POST** `/api/simulate-behavior`

Simulate the impact of behavior changes on energy consumption.

**Request Body:**
```json
{
  "currentConsumption": 6000,
  "acHoursBefore": 8,
  "acHoursAfter": 6,
  "upgradeAppliances": false,
  "ledBulbsBefore": 0,
  "ledBulbsAfter": 10
}
```

**Parameters:**
- `currentConsumption` (number): Current annual consumption in kWh
- `acHoursBefore` (number): Current daily AC hours in summer
- `acHoursAfter` (number): Proposed daily AC hours in summer
- `upgradeAppliances` (boolean): Whether to upgrade to energy-efficient appliances
- `ledBulbsBefore` (number): Current number of LED bulbs
- `ledBulbsAfter` (number): Proposed number of LED bulbs

**Response:**
```json
{
  "beforeConsumption": 6000,
  "afterConsumption": 5200,
  "savings": 800,
  "percentageReduction": 13.3,
  "monthlySavings": 12.5,
  "annualSavings": 150
}
```

---

### 4. Appliance Breakdown

**POST** `/api/appliance-breakdown`

Get detailed cost breakdown by appliance type.

**Request Body:**
```json
{
  "totalConsumption": 6000,
  "hasAC": true,
  "hasWaterHeater": true,
  "hasWashingMachine": true,
  "hasDishwasher": false,
  "numRefrigerators": 1
}
```

**Response:**
```json
{
  "totalConsumption": 6000,
  "totalCost": 900,
  "breakdown": [
    {
      "appliance": "Air Conditioning",
      "consumption": 2400,
      "cost": 360,
      "percentage": 40
    },
    {
      "appliance": "Water Heater",
      "consumption": 1200,
      "cost": 180,
      "percentage": 20
    }
  ]
}
```

---

### 5. Seasonal Forecast

**POST** `/api/seasonal-forecast`

Get 12-month consumption and cost forecast based on Jordan's climate patterns.

**Request Body:**
```json
{
  "baseConsumption": 6000,
  "location": "Amman",
  "houseSize": 150,
  "residents": 4
}
```

**Response:**
```json
{
  "annualTotal": 6000,
  "annualCost": 900,
  "monthlyForecast": [
    {
      "month": "January",
      "consumption": 450,
      "cost": 67.5
    },
    {
      "month": "July",
      "consumption": 650,
      "cost": 97.5
    }
  ]
}
```

---

### 6. Solar Calculator

**POST** `/api/solar-calculator`

Calculate solar panel system size, costs, and ROI for your household.

**Request Body:**
```json
{
  "annualConsumption": 6000,
  "roofArea": 50,
  "budget": 5000
}
```

**Parameters:**
- `annualConsumption` (number): Annual electricity consumption in kWh
- `roofArea` (number): Available roof area in square meters
- `budget` (number): Available budget in JOD

**Response:**
```json
{
  "recommendedSystemSize": 4.5,
  "estimatedCost": 4500,
  "annualProduction": 7200,
  "annualSavings": 1080,
  "paybackPeriod": 4.2,
  "roi": 24
}
```

---

## ❌ Error Responses

All endpoints return standard error responses:

**400 Bad Request:**
```json
{
  "error": "Invalid input: houseSize must be a positive number"
}
```

**500 Internal Server Error:**
```json
{
  "error": "Model prediction failed"
}
```

---

## 📊 Rate Limiting

- **Rate Limit:** 100 requests per minute per IP
- **Response Headers:**
  - `X-RateLimit-Limit`: Maximum requests allowed
  - `X-RateLimit-Remaining`: Remaining requests
  - `X-RateLimit-Reset`: Time when limit resets (Unix timestamp)

---

## 🧪 Testing the API

### Using cURL:

```bash
curl -X POST https://jordan-energy-platform.onrender.com/api/neighborhood-comparison \
  -H "Content-Type: application/json" \
  -d '{
    "location": "Amman",
    "houseSize": 150,
    "residents": 4,
    "currentConsumption": 6000
  }'
```

### Using Python:

```python
import requests

url = "https://jordan-energy-platform.onrender.com/api/neighborhood-comparison"
data = {
    "location": "Amman",
    "houseSize": 150,
    "residents": 4,
    "currentConsumption": 6000
}

response = requests.post(url, json=data)
print(response.json())
```

---

## 🔗 Related Links

- **Live Application:** https://jordan-energy-saver.onrender.com
- **Interactive API Docs:** https://jordan-energy-platform.onrender.com/docs
- **GitHub Repository:** Private

---

## 📝 Notes

- All consumption values are in kilowatt-hours (kWh)
- All cost values are in Jordanian Dinars (JOD)
- Electricity rate: 0.15 JOD/kWh (average)
- Model accuracy: 98.69% on test set
- Dataset: Trained on 81,000+ Jordanian household records

---

**Last Updated:** February 7, 2026  
**API Version:** 1.0  
**Status:** Production
