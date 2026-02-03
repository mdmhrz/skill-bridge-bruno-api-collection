# Skill Bridge API Documentation

This documentation covers the Skill Bridge API endpoints based on the Bruno API collection. The API powers a tutoring platform connecting students with tutors.

**Base URL:** `http://localhost:5000/`

**Authentication:** Most endpoints require authentication via inherited auth tokens (login/register first).

***

## Authentication

### Register New User
```
POST /api/auth/sign-up/email
```
**Body:**
```json
{
  "name": "Maria",
  "email": "maria@example.com",
  "password": "password123",
  "avatar": "https://example.com/image.png",
  "phone": "01824975616"
}
```

### Login
```
POST /api/auth/sign-in/email
```
**Body:**
```json
{
  "email": "tutor3@example.com",
  "password": "password123"
}
```

### Get Current User
```
GET /api/user/current-user/me
```

***

## Categories

### Get All Categories
```
GET /api/categories
```

### Create Category
```
POST /api/categories
```

***

## Tutor Management

### Create Tutor Profile
```
POST /api/tutor
```
**Body:**
```json
{
  "bio": "Experienced web developer teaching HTML, CSS, and modern frameworks.",
  "title": "Web Development Tutor",
  "experience": 3,
  "hourlyRate": 15.50,
  "languages": ["English"],
  "education": "B.Sc. in Computer Science, North South University",
  "categories": [3]
}
```

### Get All Tutors
```
GET /api/tutor
```
**Query Params:**
- `search`: title, language, username, user email, categories
- `sortOrder`: asc/desc
- `experience`: 5
- `sortBy`: createdAt, rating, totalReviews, experience, hourlyRate
- `limit`: 1
- `page`: 1
- `totalReviews`: 0
- `rating`: 0

### Get Tutor by ID
```
GET /api/tutor/{tutorId}
```
Example: `/api/tutor/b9cbe7cc-252e-413d-a04d-f73e8343e366`

### Update Tutor Profile
```
PUT /api/tutor
```
**Body:**
```json
{
  "categories": [2,6],
  "name": "Mobarak Hossain Razu"
}
```

### Delete Tutor Profile
```
DELETE /api/tutor
```

***

## Availability

### Create Availability
```
POST /api/availability
```
**Body:**
```json
{
  "tutorProfileId": "89497bc9-6f30-4c4c-8420-86e9821fe136",
  "dayOfWeek": "MONDAY",
  "startTime": "11:00",
  "endTime": "17:00"
}
```

### Update Availability
```
PUT /api/availability/{availabilityId}
```
**Body:**
```json
{
  "dayOfWeek": "MONDAY",
  "startTime": "01:00",
  "endTime": "03:00"
}
```
Example: `/api/availability/86f9ed9d-06f2-4b2b-a257-d3f3ad5e219e`

***

## Booking

### Create Booking
```
POST /api/booking
```
**Body:**
```json
{
  "tutorProfileId": "89497bc9-6f30-4c4c-8420-86e9821fe136",
  "scheduledDate": "2026-02-10T15:00:00.000Z",
  "duration": 60,
  "totalPrice": "1200.00",
  "categoryId": "2"
}
```

### Get Student Bookings
```
GET /api/booking
```

### Get Booking by ID
```
GET /api/booking
```
*Note: Both endpoints use same path - likely differentiated by auth context or params*

***

## Reviews

### Create Review
```
POST /api/review
```
**Body:**
```json
{
  "bookingId": "92669457-df00-42eb-bd00-0f82d18b0424",
  "tutorProfileId": "89497bc9-6f30-4c4c-8420-86e9821fe136",
  "rating": 5,
  "comment": "The session was very helpful and well-structured!"
}
```

### Update Review
```
PUT /api/review/{reviewId}
```
**Body:**
```json
{
  "rating": 3,
  "comment": "The session was very helpful and well-structured!"
}
```
Example: `/api/review/e03824a7-2342-4d09-855b-2ba32d7ade7c`

### Delete Review
```
DELETE /api/review/{reviewId}
```
Example: `/api/review/e03824a7-2342-4d09-855b-2ba32d7ade7c`

***

## Users

### Get All Users
```
GET /api/users
```

***

## Headers (Common)
All requests include:
```
Origin: http://localhost:3000
```

## Environment Variables
```
BASE_URL: http://localhost:5000/
```

**Note:** Some endpoints may need URL/path corrections (e.g., User/get_all_user.bru missing BASE_URL prefix). Test thoroughly before production use.

Would you like me to add response examples or OpenAPI spec generation?