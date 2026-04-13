# API Testing Portfolio - Postman Collection

Simple API testing portfolio built with Postman using DummyJSON API.

## 🎯 What's Tested

| Request | Method | Type | Endpoint |
|---------|--------|------|----------|
| Get All Users | GET | Positive | `/users` |
| Get User by ID | GET | Positive | `/users/1` |
| Create User | POST | Positive | `/users/add` |
| Create User | POST | Negative | `/users/invalid-endpoint` |
| Update User | PUT | Positive | `/users/1` |
| Update User | PUT | Negative | `/users/99999` |
| Delete User | DELETE | Positive | `/users/1` |
| Delete User | DELETE | Negative | `/users/99999` |

**Test Coverage:**
- ✅ Status code validation (200, 201, 404)
- ✅ Response time check (< 500ms)
- ✅ Response data validation
- ✅ Error handling for invalid requests

## 🚀 How to Use

### Option 1: Import to Postman
1. Download `API-Testing-Portfolio-Jefry-Kurniawan.json`
2. Open Postman → **Import** → Select the file
3. Run requests individually or use **Collection Runner**

### Option 2: Run with Newman (CLI)
```bash
# Install Newman globally
npm install -g newman

# Run the collection
newman run API-Testing-Portfolio-Jefry-Kurniawan.json