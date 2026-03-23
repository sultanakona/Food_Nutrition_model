# 🥗 Food Nutrition Model - EatWise Pro API

A comprehensive machine learning and optimization-based system for personalized meal planning with medical-grade nutrition analysis. This project combines USDA nutritional data with linear programming to generate optimized, personalized daily, weekly, and monthly meal plans based on individual health profiles.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Project Architecture](#project-architecture)
- [Installation](#installation)
- [Project Structure](#project-structure)
- [Usage](#usage)
- [API Endpoints](#api-endpoints)
- [Data Pipeline](#data-pipeline)
- [Technical Details](#technical-details)
- [Requirements](#requirements)
- [License](#license)

---

## 🎯 Overview

**EatWise Pro** is an intelligent nutrition planning system that:
- Analyzes user health metrics (age, weight, height, activity level, fitness goals)
- Calculates personalized nutritional targets using the Mifflin-St Jeor equation
- Generates optimal meal plans using linear programming (PuLP solver)
- Handles medical conditions (diabetes, allergies) with smart food filtering
- Provides real-time meal recommendations with macro/micronutrient breakdown

**Key Innovation:** Uses constraint-based optimization to find feasible meal combinations that meet precise nutritional targets while respecting user constraints.

---

## ✨ Features

### Core Functionality
- ✅ **Personalized Calorie Calculation** - BMR & TDEE computation based on Mifflin-St Jeor equation
- ✅ **Multiple Time Horizons** - Daily, weekly, and monthly meal plans
- ✅ **Medical-Grade Filtering** - Diabetes support, allergy management
- ✅ **Macro Optimization** - Precision targeting of protein, carbs, and fats
- ✅ **Volume-to-Weight Conversion** - Density-based portion management
- ✅ **REST API** - FastAPI-powered endpoints for seamless integration

### Supported Fitness Goals
- Extreme Weight Loss (-1000 cal deficit)
- Weight Loss (-500 cal deficit)
- Maintain Current Weight
- Muscle Gain (+400 cal surplus)
- Extreme Muscle Gain (+800 cal surplus)

### Activity Levels
- Sedentary (1.2x BMR)
- Lightly Active (1.375x BMR)
- Moderately Active (1.55x BMR)
- Very Active (1.725x BMR)
- Extra Active (1.9x BMR)

---

## 🏗️ Project Architecture
