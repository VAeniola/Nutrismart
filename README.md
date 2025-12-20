# NutriSmart

**NutriSmart** is a personalized nutrition companion web application that helps users discover healthy meal recommendations tailored to their individual health profile, conditions, and dietary goals.

The app empowers users to make informed food choices by providing AI-driven meal suggestions based on their age, gender, weight, height, activity level, allergies, medical conditions, and personal objectives (e.g., weight loss, diabetes management, etc.).

## Features

- **User Registration & Secure Authentication**  
  Sign up, verify email with OTP, and log in securely with JWT tokens.

- **Personal Health Profile Management**  
  Create and update a detailed health profile including age, gender, weight, height, activity level, allergies, medical conditions, and dietary goals.

- **Intelligent Meal Recommendations**  
  Receive personalized meal suggestions based on your health profile and medical conditions.

- **Dashboard Overview**  
  View daily calorie goals, tracked foods, streak, health score, recommended meals, nutrition tips, and quick actions.

- **Responsive Design**  
  Fully mobile-friendly interface for use on phones, tablets, and desktops.

- **Forgot Password & Reset Flow**  
  Secure password recovery via email OTP.

## Tech Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Backend**: Node.js (assumed from API endpoints)
- **Authentication**: JWT + Email OTP verification
- **Hosting**: Render (backend), Static hosting (frontend)
- **API Endpoints**:
  - `/auth/register`
  - `/auth/login`
  - `/auth/verify-otp`
  - `/profile/create`
  - `/profile/get`
  - `/recommend`


## How It Works

1. User registers with name, email, and password.
2. OTP is sent to email for verification.
3. After verification, user logs in.
4. User completes health profile (age, conditions, goals, etc.).
5. Backend analyzes profile and returns personalized meal recommendations.
6. Dashboard displays recommendations, stats, and tips.


