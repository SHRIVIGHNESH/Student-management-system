# API Documentation - Team Members Management

## Base URL
```
http://localhost:5000/api
```

## Available Endpoints

### 1. Get All Members

**Endpoint:** `GET /members`

**Description:** Fetch all team members from database

**Request:**
```http
GET http://localhost:5000/api/members
```

**Response (200 OK):**
```json
{
  "success": true,
  "data": [
    {
      "_id": "507f1f77bcf86cd799439011",
      "fullName": "Shri Vighnesh",
      "role": "Frontend Developer",
      "email": "vighnesh@example.com",
      "contactNumber": "+91 98765 43210",
      "additionalDetails": "Passionate about UI/UX development",
      "profileImage": "1234567890-123456789.jpg",
      "createdAt": "2024-04-21T10:30:00.000Z",
      "updatedAt": "2024-04-21T10:30:00.000Z"
    },
    {
      "_id": "507f1f77bcf86cd799439012",
      "fullName": "Sharvesh",
      "role": "Backend Developer",
      "email": "sharvesh@example.com",
      "contactNumber": "+91 98765 43211",
      "additionalDetails": "Expert in Node.js and MongoDB",
      "profileImage": null,
      "createdAt": "2024-04-21T10:30:00.000Z",
      "updatedAt": "2024-04-21T10:30:00.000Z"
    }
  ]
}
```

---

### 2. Get Single Member

**Endpoint:** `GET /members/:id`

**Description:** Fetch a specific member by ID

**Parameters:**
- `id` (required): MongoDB member ID

**Request:**
```http
GET http://localhost:5000/api/members/507f1f77bcf86cd799439011
```

**Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "_id": "507f1f77bcf86cd799439011",
    "fullName": "Shri Vighnesh",
    "role": "Frontend Developer",
    "email": "vighnesh@example.com",
    "contactNumber": "+91 98765 43210",
    "additionalDetails": "Passionate about UI/UX development",
    "profileImage": "1234567890-123456789.jpg",
    "createdAt": "2024-04-21T10:30:00.000Z",
    "updatedAt": "2024-04-21T10:30:00.000Z"
  }
}
```

**Error Response (404 Not Found):**
```json
{
  "success": false,
  "message": "Member not found"
}
```

---

### 3. Create Member

**Endpoint:** `POST /members`

**Description:** Create a new team member with optional profile image

**Headers:**
```
Content-Type: multipart/form-data
```

**Body Parameters:**
- `fullName` (required): String, max 100 characters
- `role` (required): String, max 100 characters
- `email` (required): String, must be valid email, unique
- `contactNumber` (required): String, phone number
- `additionalDetails` (optional): String, text field
- `profileImage` (optional): File, max 5MB, formats: jpeg, jpg, png, gif

**Request:**
```bash
curl -X POST http://localhost:5000/api/members \
  -F "fullName=John Doe" \
  -F "role=Full Stack Developer" \
  -F "email=john@example.com" \
  -F "contactNumber=+91 9876543210" \
  -F "additionalDetails=Experienced developer with 5 years experience" \
  -F "profileImage=@/path/to/photo.jpg"
```

**Response (201 Created):**
```json
{
  "success": true,
  "message": "Member created successfully",
  "data": {
    "_id": "507f1f77bcf86cd799439013",
    "fullName": "John Doe",
    "role": "Full Stack Developer",
    "email": "john@example.com",
    "contactNumber": "+91 9876543210",
    "additionalDetails": "Experienced developer with 5 years experience",
    "profileImage": "1234567890-987654321.jpg",
    "createdAt": "2024-04-21T10:35:00.000Z",
    "updatedAt": "2024-04-21T10:35:00.000Z"
  }
}
```

**Error Response (400 Bad Request):**
```json
{
  "success": false,
  "message": "Please provide all required fields"
}
```

**Error Response (400 Duplicate Email):**
```json
{
  "success": false,
  "message": "Member with this email already exists"
}
```

**Error Response (413 File Too Large):**
```json
{
  "success": false,
  "message": "File too large"
}
```

---

### 4. Update Member

**Endpoint:** `PUT /members/:id`

**Description:** Update member details and/or profile image

**Parameters:**
- `id` (required): MongoDB member ID

**Headers:**
```
Content-Type: multipart/form-data
```

**Body Parameters:**
- `fullName` (optional): String
- `role` (optional): String
- `email` (optional): String (must be unique)
- `contactNumber` (optional): String
- `additionalDetails` (optional): String
- `profileImage` (optional): File

**Request:**
```bash
curl -X PUT http://localhost:5000/api/members/507f1f77bcf86cd799439013 \
  -F "role=Senior Full Stack Developer" \
  -F "profileImage=@/path/to/new-photo.jpg"
```

**Response (200 OK):**
```json
{
  "success": true,
  "message": "Member updated successfully",
  "data": {
    "_id": "507f1f77bcf86cd799439013",
    "fullName": "John Doe",
    "role": "Senior Full Stack Developer",
    "email": "john@example.com",
    "contactNumber": "+91 9876543210",
    "additionalDetails": "Experienced developer with 5 years experience",
    "profileImage": "1234567890-987654322.jpg",
    "createdAt": "2024-04-21T10:35:00.000Z",
    "updatedAt": "2024-04-21T10:40:00.000Z"
  }
}
```

---

### 5. Delete Member

**Endpoint:** `DELETE /members/:id`

**Description:** Delete a team member and their profile image

**Parameters:**
- `id` (required): MongoDB member ID

**Request:**
```bash
curl -X DELETE http://localhost:5000/api/members/507f1f77bcf86cd799439013
```

**Response (200 OK):**
```json
{
  "success": true,
  "message": "Member deleted successfully",
  "data": {
    "_id": "507f1f77bcf86cd799439013",
    "fullName": "John Doe",
    "role": "Senior Full Stack Developer",
    "email": "john@example.com",
    "contactNumber": "+91 9876543210",
    "additionalDetails": "Experienced developer with 5 years experience",
    "profileImage": "1234567890-987654322.jpg",
    "createdAt": "2024-04-21T10:35:00.000Z",
    "updatedAt": "2024-04-21T10:40:00.000Z"
  }
}
```

**Error Response (404 Not Found):**
```json
{
  "success": false,
  "message": "Member not found"
}
```

---

### 6. Health Check

**Endpoint:** `GET /health`

**Description:** Check if server is running

**Request:**
```http
GET http://localhost:5000/api/health
```

**Response (200 OK):**
```json
{
  "success": true,
  "message": "Server is running"
}
```

---

## HTTP Status Codes

| Code | Meaning | Reason |
|------|---------|--------|
| 200 | OK | Request successful |
| 201 | Created | Member created successfully |
| 400 | Bad Request | Invalid input or duplicate email |
| 404 | Not Found | Member or route not found |
| 413 | Payload Too Large | File exceeds 5MB limit |
| 500 | Server Error | Internal server error |

---

## Image Upload Details

### File Specifications
- **Location:** `/uploads/` folder in backend
- **Max Size:** 5MB
- **Allowed Formats:** JPEG, JPG, PNG, GIF
- **Filename Pattern:** `[timestamp]-[random].ext`

### Image Access
- **URL Format:** `http://localhost:5000/uploads/[filename]`
- **Example:** `http://localhost:5000/uploads/1234567890-123456789.jpg`

### Frontend Integration
```javascript
// Image display
<img src={`http://localhost:5000/uploads/${member.profileImage}`} />

// FormData for upload
const formData = new FormData();
formData.append('profileImage', imageFile);
formData.append('fullName', 'John Doe');
// ... other fields
```

---

## Error Handling

### Standard Error Response
```json
{
  "success": false,
  "message": "Error description here"
}
```

### Common Errors

**Invalid Member ID:**
```json
{
  "success": false,
  "message": "Invalid member ID"
}
```

**Missing Required Fields:**
```json
{
  "success": false,
  "message": "Please fill all required fields"
}
```

**Invalid Email Format:**
```json
{
  "success": false,
  "message": "Please provide a valid email"
}
```

**Duplicate Email:**
```json
{
  "success": false,
  "message": "Member with this email already exists"
}
```

---

## Frontend Usage Example

### Using Axios

```javascript
import axios from 'axios';

const API_BASE_URL = 'http://localhost:5000/api';

// Get all members
async function getMembers() {
  const response = await axios.get(`${API_BASE_URL}/members`);
  return response.data.data;
}

// Get single member
async function getMemberById(id) {
  const response = await axios.get(`${API_BASE_URL}/members/${id}`);
  return response.data.data;
}

// Create member with image
async function addMember(memberData, imageFile) {
  const formData = new FormData();
  formData.append('fullName', memberData.fullName);
  formData.append('role', memberData.role);
  formData.append('email', memberData.email);
  formData.append('contactNumber', memberData.contactNumber);
  formData.append('additionalDetails', memberData.additionalDetails);
  if (imageFile) {
    formData.append('profileImage', imageFile);
  }

  const response = await axios.post(
    `${API_BASE_URL}/members`,
    formData,
    {
      headers: {
        'Content-Type': 'multipart/form-data',
      },
    }
  );
  return response.data;
}

// Delete member
async function deleteMember(id) {
  const response = await axios.delete(`${API_BASE_URL}/members/${id}`);
  return response.data;
}
```

---

## Testing in Postman

1. Import as new request
2. Set method to GET/POST/PUT/DELETE
3. Enter URL: `http://localhost:5000/api/members`
4. For POST/PUT with image:
   - Body tab → form-data
   - Add fields: fullName, role, email, etc.
   - Add file: profileImage (type: File)
5. Click Send
6. View response

---

## Rate Limiting

Not implemented. For production, add rate limiting middleware.

## Authentication

Not implemented. For production, add JWT authentication.

## Pagination

Not implemented. Get all members returns all records.

---

**Note:** All timestamps are in UTC ISO 8601 format.
