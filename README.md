# dev-AI-Insurance-Swiggy
# AI Powered Insurance for Swiggy Delivery Partners 🚀

## Problem Statement

Swiggy delivery partners lose income due to external factors like heavy rain, extreme heat, pollution, or curfews. Currently, there is no system to protect their earnings during such disruptions.

## Solution Overview

We propose an AI-powered parametric insurance platform that provides automatic compensation to delivery workers when they are unable to work due to external conditions.

## Target Persona

Swiggy delivery partners working in urban areas who depend on daily earnings.

## Weekly Premium Model

Workers pay a small weekly premium (₹20–₹50) based on risk level:

* Low risk area → ₹20/week
* Medium risk → ₹30/week
* High risk → ₹50/week

## Parametric Triggers

Payouts are automatically triggered when:

* Rainfall > 50mm
* Temperature > 42°C
* AQI > 300
* Government curfew announced

## AI Integration

* Predicts high-risk zones using historical weather data
* Dynamically adjusts premium pricing
* Detects fraudulent claims using anomaly detection

## Application Workflow

1. User registers on platform
2. Selects insurance plan
3. Pays weekly premium
4. System monitors real-time data (weather, AQI)
5. If disruption detected → automatic claim triggered
6. Payout credited instantly

## Tech Stack

* Frontend: React.js
* Backend: Spring Boot (Java)
* Database: MySQL
* APIs: Weather API
* AI/ML: Python

## Future Scope

* Integration with Swiggy platform
* Real-time GPS tracking
* Advanced fraud detection
* Mobile application development

