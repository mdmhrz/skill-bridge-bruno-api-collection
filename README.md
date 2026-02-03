# Skill-Bridge API Documentation

A comprehensive tutor-student booking platform API that connects students with qualified tutors across various categories.

## Table of Contents

- [Overview](#overview)
- [Base URL](#base-url)
- [Authentication](#authentication)
- [API Endpoints](#api-endpoints)
  - [Authentication](#authentication-endpoints)
  - [User Management](#user-management)
  - [Tutor Profiles](#tutor-profiles)
  - [Categories](#categories)
  - [Availability](#availability)
  - [Bookings](#bookings)
  - [Reviews](#reviews)
- [Data Models](#data-models)
- [Error Handling](#error-handling)

---

## Overview

Skill-Bridge is a platform that facilitates connections between students and tutors. The API supports user registration, tutor profile management, booking sessions, availability scheduling, and review systems.

### Key Features

- User authentication and authorization
- Tutor profile creation and management
- Category-based tutor filtering
- Real-time availability management
- Booking and scheduling system
- Review and rating system
- Multi-language support

---

## Base URL

```
http://localhost:5000/
```

### Environment Variables

The API uses the following environment configuration:

- **BASE_URL**: `http://localhost:5000/`

---

## Authentication

The API uses session-based authentication. Most endpoints require authentication tokens passed via headers.

### Authentication Flow

1. Register a new user or login with existing credentials
2. Receive authentication token
3. Include token in subsequent requests using `auth: inherit`

---

## API Endpoints

### Authentication Endpoints

#### 1. Register User

Create a new user account.

**Endpoint:** `POST /api/auth/sign-up/email`

**Headers:**
```
Origin: http://localhost:3000
Content-Type: application/json
```

**Request Body:**
```json
{
  "name": "Maria",
  "email": "maria@example.com",
  "password": "password123",
  "avatar": "https://example.com/image.png",
  "phone": "01824975616"
}
```

**Response:** 
- `201 Created` - User successfully registered
- `400 Bad Request` - Invalid input data
- `409 Conflict` - Email already exists

---

#### 2. Login

Authenticate an existing user.

**Endpoint:** `POST /api/auth/sign-in/email`

**Headers:**
```
Origin: http://localhost:3000
Content-Type: application/json
```

**Request Body:**
```json
{
  "email": "tutor3@example.com",
  "password": "password123"
}
```

**Response:**
- `200 OK` - Authentication successful (returns session token)
- `401 Unauthorized` - Invalid credentials
- `403 Forbidden` - Account banned or inactive

---

#### 3. Get Current User

Retrieve the authenticated user's profile information.

**Endpoint:** `GET /api/user/current-user/me`

**Headers:**
```
Origin: http://localhost:3000
Authorization: Bearer {token}
```

**Response:**
```json
{
  "id": "uuid",
  "name": "string",
  "email": "string",
  "image": "string|null",
  "phone": "string|null",
  "role": "STUDENT|TUTOR|ADMIN",
  "status": "ACTIVE|BANNED|INACTIVE",
  "emailVerified": "boolean",
  "createdAt": "datetime",
  "updatedAt": "datetime"
}
```

---

### User Management

#### 1. Get All Users

Retrieve a list of all users (Admin only).

**Endpoint:** `GET /api/users`

**Authentication:** Required

**Response:**
- `200 OK` - List of users
- `403 Forbidden` - Insufficient permissions

---

### Tutor Profiles

#### 1. Create Tutor Profile

Create a new tutor profile for the authenticated user.

**Endpoint:** `POST /api/tutor`

**Headers:**
```
Origin: http://localhost:3000
Content-Type: application/json
Authorization: Bearer {token}
```

**Request Body:**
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

**Field Descriptions:**
- `bio` (string): Tutor's biography and teaching approach
- `title` (string): Professional title or expertise area
- `experience` (integer): Years of teaching/professional experience
- `hourlyRate` (decimal): Rate per hour in local currency
- `languages` (array): Languages the tutor can teach in
- `education` (string): Educational background
- `categories` (array): Category IDs the tutor teaches

**Response:**
- `201 Created` - Tutor profile created successfully
- `400 Bad Request` - Invalid input data
- `409 Conflict` - Tutor profile already exists for this user

---

#### 2. Get All Tutors

Retrieve a list of tutors with optional filtering and sorting.

**Endpoint:** `GET /api/tutor`

**Query Parameters:**
- `search` (string): Search by title, language (case-specific), username, email, or categories
- `sortBy` (string): Sort field - `createdAt`, `rating`, `totalReviews`, `experience`, `hourlyRate`
- `sortOrder` (string): `asc` or `desc` (default: `desc`)
- `experience` (integer): Filter by minimum years of experience
- `rating` (decimal): Filter by minimum rating
- `totalReviews` (integer): Filter by minimum number of reviews
- `limit` (integer): Number of results per page (pagination)
- `page` (integer): Page number (pagination)

**Example Request:**
```
GET /api/tutor?search=python&sortBy=rating&sortOrder=desc&limit=10&page=1
```

**Response:**
```json
{
  "data": [
    {
      "id": "uuid",
      "userId": "uuid",
      "bio": "string",
      "title": "string",
      "experience": "integer",
      "hourlyRate": "decimal",
      "rating": "decimal",
      "totalReviews": "integer",
      "isVerified": "boolean",
      "languages": ["string"],
      "education": "string",
      "user": {
        "name": "string",
        "email": "string",
        "image": "string|null"
      },
      "categories": [
        {
          "category": {
            "id": "integer",
            "name": "string",
            "slug": "string"
          }
        }
      ],
      "createdAt": "datetime",
      "updatedAt": "datetime"
    }
  ],
  "pagination": {
    "page": "integer",
    "limit": "integer",
    "total": "integer",
    "totalPages": "integer"
  }
}
```

---

#### 3. Get Tutor by ID

Retrieve detailed information about a specific tutor.

**Endpoint:** `GET /api/tutor/{tutorProfileId}`

**Headers:**
```
Origin: http://localhost:3000
```

**Path Parameters:**
- `tutorProfileId` (uuid): The tutor profile ID

**Example:**
```
GET /api/tutor/b9cbe7cc-252e-413d-a04d-f73e8343e366
```

**Response:**
```json
{
  "id": "uuid",
  "userId": "uuid",
  "bio": "string",
  "title": "string",
  "experience": "integer",
  "hourlyRate": "decimal",
  "rating": "decimal",
  "totalReviews": "integer",
  "isVerified": "boolean",
  "languages": ["string"],
  "education": "string",
  "user": {
    "id": "uuid",
    "name": "string",
    "email": "string",
    "image": "string|null"
  },
  "categories": [
    {
      "category": {
        "id": "integer",
        "name": "string",
        "slug": "string",
        "description": "string"
      }
    }
  ],
  "availability": [
    {
      "id": "uuid",
      "dayOfWeek": "MONDAY",
      "startTime": "09:00",
      "endTime": "17:00",
      "isActive": "boolean"
    }
  ],
  "reviews": [
    {
      "id": "uuid",
      "rating": "integer",
      "comment": "string",
      "student": {
        "name": "string"
      },
      "createdAt": "datetime"
    }
  ],
  "createdAt": "datetime",
  "updatedAt": "datetime"
}
```

---

#### 4. Update Tutor Profile

Update the authenticated tutor's profile information.

**Endpoint:** `PUT /api/tutor`

**Headers:**
```
Origin: http://localhost:3000
Content-Type: application/json
Authorization: Bearer {token}
```

**Request Body:**
```json
{
  "bio": "string (optional)",
  "title": "string (optional)",
  "experience": "integer (optional)",
  "hourlyRate": "decimal (optional)",
  "languages": ["string"] (optional),
  "education": "string (optional)",
  "categories": [2, 6],
  "name": "Mobarak Hossain Razu"
}
```

**Note:** Only fields that need to be updated should be included in the request body.

**Response:**
- `200 OK` - Profile updated successfully
- `400 Bad Request` - Invalid input data
- `403 Forbidden` - Not authorized to update this profile
- `404 Not Found` - Tutor profile not found

---

#### 5. Delete Tutor Profile

Delete the authenticated tutor's profile.

**Endpoint:** `DELETE /api/tutor`

**Headers:**
```
Origin: http://localhost:3000
Authorization: Bearer {token}
```

**Response:**
- `200 OK` - Profile deleted successfully
- `403 Forbidden` - Not authorized to delete this profile
- `404 Not Found` - Tutor profile not found

---

### Categories

#### 1. Get All Categories

Retrieve a list of all available tutoring categories.

**Endpoint:** `GET /api/categories`

**Headers:**
```
Origin: http://localhost:3000
```

**Response:**
```json
[
  {
    "id": "integer",
    "name": "string",
    "slug": "string",
    "description": "string|null",
    "icon": "string|null",
    "isActive": "boolean",
    "createdAt": "datetime",
    "updatedAt": "datetime"
  }
]
```

**Example Response:**
```json
[
  {
    "id": 1,
    "name": "Programming",
    "slug": "programming",
    "description": "Learn various programming languages and frameworks",
    "icon": "code-icon.svg",
    "isActive": true,
    "createdAt": "2025-01-15T10:00:00Z",
    "updatedAt": "2025-01-15T10:00:00Z"
  },
  {
    "id": 2,
    "name": "Data Science",
    "slug": "data-science",
    "description": "Master data analysis, machine learning, and AI",
    "icon": "data-icon.svg",
    "isActive": true,
    "createdAt": "2025-01-15T10:00:00Z",
    "updatedAt": "2025-01-15T10:00:00Z"
  }
]
```

---

#### 2. Create Category

Create a new category (Admin only).

**Endpoint:** `POST /api/categories`

**Headers:**
```
Origin: http://localhost:3000
Authorization: Bearer {token}
```

**Request Body:**
```json
{
  "name": "string",
  "slug": "string",
  "description": "string (optional)",
  "icon": "string (optional)"
}
```

**Response:**
- `201 Created` - Category created successfully
- `400 Bad Request` - Invalid input data
- `403 Forbidden` - Insufficient permissions
- `409 Conflict` - Category name or slug already exists

---

### Availability

#### 1. Create Availability

Add availability slots for a tutor.

**Endpoint:** `POST /api/availability`

**Authentication:** Required (Tutor only)

**Request Body:**
```json
{
  "tutorProfileId": "89497bc9-6f30-4c4c-8420-86e9821fe136",
  "dayOfWeek": "MONDAY",
  "startTime": "11:00",
  "endTime": "17:00"
}
```

**Field Descriptions:**
- `tutorProfileId` (uuid): The tutor's profile ID
- `dayOfWeek` (enum): Day of the week - `MONDAY`, `TUESDAY`, `WEDNESDAY`, `THURSDAY`, `FRIDAY`, `SATURDAY`, `SUNDAY`
- `startTime` (string): Start time in 24-hour format (HH:mm)
- `endTime` (string): End time in 24-hour format (HH:mm)

**Response:**
- `201 Created` - Availability created successfully
- `400 Bad Request` - Invalid time range or overlapping slots
- `403 Forbidden` - Not authorized

---

#### 2. Update Availability

Update an existing availability slot.

**Endpoint:** `PUT /api/availability/{availabilityId}`

**Authentication:** Required (Tutor only)

**Path Parameters:**
- `availabilityId` (uuid): The availability slot ID

**Request Body:**
```json
{
  "dayOfWeek": "MONDAY",
  "startTime": "01:00",
  "endTime": "03:00"
}
```

**Example:**
```
PUT /api/availability/86f9ed9d-06f2-4b2b-a257-d3f3ad5e219e
```

**Response:**
- `200 OK` - Availability updated successfully
- `400 Bad Request` - Invalid input data
- `403 Forbidden` - Not authorized to update this availability
- `404 Not Found` - Availability slot not found

---

### Bookings

#### 1. Create Booking

Book a session with a tutor.

**Endpoint:** `POST /api/booking`

**Authentication:** Required (Student only)

**Request Body:**
```json
{
  "tutorProfileId": "89497bc9-6f30-4c4c-8420-86e9821fe136",
  "scheduledDate": "2026-02-10T15:00:00.000Z",
  "duration": 60,
  "totalPrice": "1200.00",
  "categoryId": "2",
  "notes": "string (optional)"
}
```

**Field Descriptions:**
- `tutorProfileId` (uuid): The tutor's profile ID
- `scheduledDate` (datetime): ISO 8601 formatted date and time for the session
- `duration` (integer): Session duration in minutes
- `totalPrice` (decimal): Total cost for the session
- `categoryId` (string): Category ID for the session
- `notes` (string, optional): Additional notes or requirements for the session

**Response:**
```json
{
  "id": "uuid",
  "studentId": "uuid",
  "tutorProfileId": "uuid",
  "categoryId": "string",
  "scheduledDate": "datetime",
  "duration": "integer",
  "totalPrice": "decimal",
  "status": "CONFIRMED",
  "notes": "string|null",
  "meetingLink": "string|null",
  "createdAt": "datetime",
  "updatedAt": "datetime"
}
```

**Status Codes:**
- `201 Created` - Booking created successfully
- `400 Bad Request` - Invalid input or tutor not available
- `403 Forbidden` - Not authorized
- `409 Conflict` - Time slot already booked

---

#### 2. Get Student Bookings

Retrieve all bookings for the authenticated student.

**Endpoint:** `GET /api/booking`

**Authentication:** Required (Student)

**Query Parameters (Optional):**
- `status` (enum): Filter by booking status - `CONFIRMED`, `COMPLETED`, `CANCELLED`
- `sortBy` (string): Sort by field - `scheduledDate`, `createdAt`
- `sortOrder` (string): `asc` or `desc`

**Response:**
```json
{
  "bookings": [
    {
      "id": "uuid",
      "tutorProfileId": "uuid",
      "scheduledDate": "datetime",
      "duration": "integer",
      "totalPrice": "decimal",
      "status": "CONFIRMED",
      "notes": "string|null",
      "meetingLink": "string|null",
      "tutorProfile": {
        "title": "string",
        "user": {
          "name": "string",
          "email": "string"
        }
      },
      "createdAt": "datetime"
    }
  ]
}
```

---

#### 3. Get Booking by ID

Retrieve details of a specific booking.

**Endpoint:** `GET /api/booking/{bookingId}`

**Authentication:** Required

**Path Parameters:**
- `bookingId` (uuid): The booking ID

**Response:**
```json
{
  "id": "uuid",
  "studentId": "uuid",
  "tutorProfileId": "uuid",
  "categoryId": "string|null",
  "scheduledDate": "datetime",
  "duration": "integer",
  "totalPrice": "decimal",
  "status": "CONFIRMED|COMPLETED|CANCELLED",
  "notes": "string|null",
  "meetingLink": "string|null",
  "cancellationReason": "string|null",
  "cancelledAt": "datetime|null",
  "completedAt": "datetime|null",
  "student": {
    "name": "string",
    "email": "string"
  },
  "tutorProfile": {
    "title": "string",
    "hourlyRate": "decimal",
    "user": {
      "name": "string"
    }
  },
  "review": {
    "id": "uuid",
    "rating": "integer",
    "comment": "string"
  } | null,
  "createdAt": "datetime",
  "updatedAt": "datetime"
}
```

**Status Codes:**
- `200 OK` - Booking retrieved successfully
- `403 Forbidden` - Not authorized to view this booking
- `404 Not Found` - Booking not found

---

### Reviews

#### 1. Create Review

Create a review for a completed booking.

**Endpoint:** `POST /api/review`

**Authentication:** Required (Student only)

**Request Body:**
```json
{
  "bookingId": "92669457-df00-42eb-bd00-0f82d18b0424",
  "tutorProfileId": "89497bc9-6f30-4c4c-8420-86e9821fe136",
  "rating": 5,
  "comment": "The session was very helpful and well-structured!"
}
```

**Field Descriptions:**
- `bookingId` (uuid): The completed booking ID
- `tutorProfileId` (uuid): The tutor's profile ID
- `rating` (integer): Rating from 1 to 5 stars
- `comment` (string, optional): Written feedback about the session

**Validation Rules:**
- Rating must be between 1 and 5
- Booking must be in `COMPLETED` status
- Student can only review their own bookings
- One review per booking

**Response:**
```json
{
  "id": "uuid",
  "bookingId": "uuid",
  "studentId": "uuid",
  "tutorProfileId": "uuid",
  "rating": "integer",
  "comment": "string|null",
  "isVisible": "boolean",
  "createdAt": "datetime",
  "updatedAt": "datetime"
}
```

**Status Codes:**
- `201 Created` - Review created successfully
- `400 Bad Request` - Invalid input or booking not completed
- `403 Forbidden` - Not authorized to review this booking
- `409 Conflict` - Review already exists for this booking

---

#### 2. Update Review

Update an existing review.

**Endpoint:** `PUT /api/review/{reviewId}`

**Authentication:** Required (Student - review owner only)

**Path Parameters:**
- `reviewId` (uuid): The review ID

**Request Body:**
```json
{
  "rating": 3,
  "comment": "Updated: The session was helpful overall."
}
```

**Example:**
```
PUT /api/review/e03824a7-2342-4d09-855b-2ba32d7ade7c
```

**Response:**
- `200 OK` - Review updated successfully
- `400 Bad Request` - Invalid input data
- `403 Forbidden` - Not authorized to update this review
- `404 Not Found` - Review not found

---

#### 3. Delete Review

Delete a review.

**Endpoint:** `DELETE /api/review/{reviewId}`

**Authentication:** Required (Student - review owner or Admin)

**Path Parameters:**
- `reviewId` (uuid): The review ID

**Example:**
```
DELETE /api/review/e03824a7-2342-4d09-855b-2ba32d7ade7c
```

**Response:**
- `200 OK` - Review deleted successfully
- `403 Forbidden` - Not authorized to delete this review
- `404 Not Found` - Review not found

**Note:** Deleting a review will recalculate the tutor's average rating and total review count.

---

## Data Models

### User Model

```typescript
{
  id: string (uuid)
  name: string
  email: string (unique)
  image: string | null
  emailVerified: boolean (default: false)
  phone: string | null
  isBanned: boolean (default: false)
  bannedReason: string | null
  role: "STUDENT" | "TUTOR" | "ADMIN" (default: STUDENT)
  status: "ACTIVE" | "BANNED" | "INACTIVE" (default: ACTIVE)
  createdAt: datetime
  updatedAt: datetime
}
```

---

### Tutor Profile Model

```typescript
{
  id: string (uuid)
  userId: string (unique)
  bio: string | null
  title: string | null
  experience: number | null
  hourlyRate: decimal
  rating: decimal | null (0-5, default: 0)
  totalReviews: number (default: 0)
  isVerified: boolean (default: false)
  languages: string[]
  education: string | null
  createdAt: datetime
  updatedAt: datetime
}
```

---

### Category Model

```typescript
{
  id: number (auto-increment)
  name: string (unique)
  slug: string (unique)
  description: string | null
  icon: string | null
  isActive: boolean (default: true)
  createdAt: datetime
  updatedAt: datetime
}
```

---

### Availability Model

```typescript
{
  id: string (uuid)
  tutorProfileId: string
  dayOfWeek: "MONDAY" | "TUESDAY" | "WEDNESDAY" | "THURSDAY" | "FRIDAY" | "SATURDAY" | "SUNDAY"
  startTime: string (HH:mm format)
  endTime: string (HH:mm format)
  isActive: boolean (default: true)
  createdAt: datetime
  updatedAt: datetime
}
```

---

### Booking Model

```typescript
{
  id: string (uuid)
  studentId: string
  tutorProfileId: string
  categoryId: string | null
  scheduledDate: datetime
  duration: number (minutes)
  totalPrice: decimal
  status: "CONFIRMED" | "COMPLETED" | "CANCELLED" (default: CONFIRMED)
  notes: string | null
  meetingLink: string | null
  cancellationReason: string | null
  cancelledAt: datetime | null
  completedAt: datetime | null
  createdAt: datetime
  updatedAt: datetime
}
```

---

### Review Model

```typescript
{
  id: string (uuid)
  bookingId: string (unique)
  studentId: string
  tutorProfileId: string
  rating: number (1-5)
  comment: string | null
  isVisible: boolean (default: true)
  createdAt: datetime
  updatedAt: datetime
}
```

---

## Error Handling

The API uses standard HTTP status codes to indicate the success or failure of requests.

### Common Status Codes

| Status Code | Description |
|-------------|-------------|
| 200 OK | Request succeeded |
| 201 Created | Resource created successfully |
| 400 Bad Request | Invalid request data or parameters |
| 401 Unauthorized | Authentication required or failed |
| 403 Forbidden | Insufficient permissions |
| 404 Not Found | Resource not found |
| 409 Conflict | Resource conflict (duplicate, constraint violation) |
| 422 Unprocessable Entity | Validation error |
| 500 Internal Server Error | Server error |

### Error Response Format

```json
{
  "error": {
    "code": "string",
    "message": "string",
    "details": "object | null"
  }
}
```

**Example Error Response:**

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": {
      "email": "Email is already in use",
      "rating": "Rating must be between 1 and 5"
    }
  }
}
```

---

## Additional Notes

### Authentication Headers

Most endpoints require authentication. Include the authentication token in your requests:

```
Authorization: Bearer {your-token-here}
```

### Date/Time Format

All datetime fields use ISO 8601 format:
```
2026-02-10T15:00:00.000Z
```

### Decimal Fields

Decimal values (prices, ratings) are returned as strings to maintain precision:
```json
{
  "hourlyRate": "15.50",
  "totalPrice": "1200.00"
}
```

### Pagination

Endpoints that return lists support pagination via query parameters:
- `limit`: Number of items per page (default: 10)
- `page`: Page number (default: 1)

Response includes pagination metadata:
```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 45,
    "totalPages": 5
  }
}
```

---

## Support

For issues, questions, or contributions, please refer to the project repository.

**Repository:** [mdmhrz/skill-bridge-bruno-api-collection](https://github.com/mdmhrz/skill-bridge-bruno-api-collection)

---

## License

This API documentation is provided as-is for the Skill-Bridge platform.