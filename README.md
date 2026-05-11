# 🌍 CountryPeek

CountryPeek is a React application that allows users to search for countries and view detailed information using the RestCountries API.

This project was built as part of the Kalvium Front-end Web Development assignment series.

---

# 🚀 Features

## ✅ Part 2 Features
- Search countries using the RestCountries API
- Responsive country card grid
- Loading and error states
- Country cards displaying:
  - Flag
  - Country name
  - Population
  - Region
  - Capital
- Navigation using React Router

---

## ✅ Part 3 Features
- Dynamic Country Detail Page
- Custom React Hook (`useCountry`)
- Fetch country data using country code (`cca3`)
- Display:
  - Flag
  - Common Name
  - Official Name
  - Population
  - Region
  - Subregion
  - Capital
  - Languages
  - Currencies
  - Border Country Codes
- Back button using `useNavigate(-1)`
- Loading & error handling on detail page
- Responsive layout for all screen sizes

---

# 🛠️ Tech Stack

- React
- Vite
- React Router DOM
- JavaScript (ES6+)
- CSS3
- RestCountries API

---

# 📂 Folder Structure

```bash
src/
│
├── components/
│   └── CountryCard.jsx
│
├── hooks/
│   └── useCountry.js
│
├── pages/
│   ├── Home.jsx
│   └── CountryPage.jsx
│
├── styles/
│   └── App.css
│
├── App.jsx
└── main.jsx
