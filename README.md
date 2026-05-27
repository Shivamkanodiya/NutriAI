# NutriAI 🥗 — Smart Nutrition Recommendation System

NutriAI is a personalized, AI-powered nutrition planner designed to provide tailored calorie targets, macronutrient breakdowns, and safe food recommendations based on a user's unique health profile, medical condition, and fitness goals. 

Unlike "black box" machine learning models, NutriAI uses a **Rule-Based AI architecture**, ensuring every recommendation is 100% explainable, scientifically backed, and medically safe.

---

## ✨ Key Features

### 1. 🧮 Scientific BMR & TDEE Engine
* Accurately calculates Basal Metabolic Rate (BMR) using the industry-standard **Mifflin–St Jeor equation**.
* Adjusts for Total Daily Energy Expenditure (TDEE) based on customizable activity levels (Sedentary to Heavy).
* Automatically calculates safe caloric surpluses or deficits depending on the user's goal (Weight Loss, Maintenance, Muscle Gain).

### 2. 📄 OCR Medical Report Scanner
* Built-in Optical Character Recognition (OCR) powered by **Tesseract.js**.
* Users can upload a photo of their medical or lab report.
* The system automatically scans the text to extract biomarkers like **Glucose, Cholesterol, and Blood Pressure**.
* Auto-detects and suggests medical conditions (e.g., Diabetes, Hypertension) based on the extracted values.

### 3. 🛡️ Condition-Safe Macro Splits (Rule-Based AI)
Dynamically adjusts protein, carbohydrate, and fat ratios based on medical conditions to ensure user safety:
* **Diabetes:** Prioritizes moderate carbs (45%), high protein (20%), and healthy fats (35%) to prevent blood sugar spikes.
* **Hypertension:** Optimizes for lower fat (30%) and higher carbs (50%) in accordance with DASH diet principles.
* **Normal:** Adjusts dynamically to perfectly support muscle gain (25% protein), weight loss (25% protein), or maintenance (20% protein).

### 4. 🥦 Intelligent Food Recommendations
* A curated, built-in database of **75+ real-world foods**.
* Automatically filters foods to match the user's dietary preferences (Veg / Non-Veg).
* Excludes dangerous foods based on medical conditions (e.g., hiding high-sugar foods for diabetics, hiding high-sodium foods for hypertension).
* Ranks and sorts recommended foods based on the user's specific fitness goal.

### 5. 📈 Smart Progress Tracking
* Users can log daily calories, body weight, and workouts.
* The system monitors compliance. If a user misses their target for 3 consecutive days, the AI intelligently recalibrates their targets and provides a clear explanation.

---

## 💻 Tech Stack

* **Frontend:** Vanilla HTML5, CSS3, JavaScript (ES6+). Features a premium glassmorphism UI, responsive mobile design, and animated backgrounds.
* **Backend:** Node.js, Express.js.
* **Data Storage:** Client-side LocalStorage for seamless, database-free user sessions and progress tracking.
* **Libraries:** Chart.js (for progress visualization), Tesseract.js (for client-side OCR).

---

## 🚀 How to Run Locally

### Prerequisites
Make sure you have [Node.js](https://nodejs.org/) installed on your machine.

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/Shivamkanodiya/NutriAi.git
   cd ai-nutrition-system
   ```

2. **Run the Backend Server**
   Open a terminal in the root directory and start the Express server:
   ```bash
   cd backend
   npm install
   node server.js
   ```
   *(The backend server will start on `http://localhost:3000`)*

3. **Run the Frontend Server**
   Open a second terminal, navigate to the frontend folder, and start the local static server:
   ```bash
   cd frontend
   node serve.js
   ```
   *(The frontend will start on `http://localhost:5500`)*

4. **Open the App**
   Open your browser and navigate to `http://localhost:5500/landing.html` to view the application!

---

## 🧠 Why Rule-Based AI?
For medical and nutritional applications, transparency is critical. Deep learning models cannot easily explain *why* they recommended a specific diet. NutriAI was built using a **Rule-Based Expert System** so that every single calorie, macro ratio, and food suggestion can be directly traced back to established nutritional science and medical safety guidelines.

---

*Disclaimer: This is an educational mini-project. It is not intended to replace professional medical advice.*
