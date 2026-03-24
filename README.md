# 🔗 URL Shortener

A simple URL shortener built with Node.js, Express, and MongoDB.

## 🚀 Features
- Shorten long URLs
- Redirect using short links
- Track visit history (timestamps)

## 🛠 Tech Stack
- Node.js
- Express
- MongoDB

## 📌 API Endpoints

### Create Short URL
POST /url
{
  "url": "https://example.com"
}

### Redirect
GET /:shortId
