# 🏷️ Label Studio White-Labeling Assignment

**Candidate:** Ansh Kumar Nimboria  
**Role:** Python Developer Intern  
**Submission for:** RoadVision.ai

---

## 📖 Project Overview
This repository contains the source code for the technical assignment to set up and customize **Label Studio**. The primary objective was to configure the local development environment, resolve build issues, and implement a white-labeled interface reflecting **Mercedes-Benz** branding.

### 🎥 [Click Here to Watch the Demo Video](https://drive.google.com/file/d/1rIraEOqYuwGXDvMqs-TJ_4Vtw_xb7ViP/view?usp=sharing)

---

## 🛠️ Key Features Implemented

### 1. 🎨 White-Labeling (UI Customization)
* **Brand Integration:** Replaced the default Label Studio branding with a high-resolution, transparent **Mercedes-Benz SVG logo**.
* **Layout Optimization:** Adjusted CSS styling (negative margins) to ensure perfect vertical alignment of the logo and tagline.
* **Clean Interface:** Removed the default "Opossum" mascot and "Did you know?" section to adhere to professional corporate standards.
* **Footer Adjustment:** Repositioned the "HumanSignal" footer using CSS transforms to improve visual hierarchy.

### 2. 🐛 Bug Fixes & Troubleshooting
* **Infinite Loading Issue:** Resolved the frontend rendering failure where the login page would hang indefinitely.
    * *Solution:* Rebuilt the static asset registry using Django's `collectstatic` command to ensure all CSS/JS files were correctly served.

---

## 🚀 How to Run Locally

Follow these steps to set up the project on your machine:

### 1. Clone the Repository
git clone [https://github.com/Opsitsansh/RoadVision_Assignment.git](https://github.com/Opsitsansh/RoadVision_Assignment.git)
cd RoadVision_Assignment

2. Set Up Virtual Environment
Bash

# Create virtual environment
python -m venv venv

# Activate it (Windows)
venv\Scripts\activate

# Activate it (Mac/Linux)
source venv/bin/activate

3. Install Dependencies
Bash

pip install -e .
pip install -r requirements.txt

4. Database Setup & Static Files
Bash

python label_studio/manage.py migrate
python label_studio/manage.py collectstatic --noinput

5. Run the Server
Bash

python label_studio/manage.py runserver
Open your browser and go to: http://127.0.0.1:8080/

📂 Files Modified
Frontend Template: label_studio/users/templates/users/new-ui/user_base.html

Static Assets: label_studio/core/static/images/mercedes.svg

Configuration: .gitignore (Updated to exclude local environment files)
