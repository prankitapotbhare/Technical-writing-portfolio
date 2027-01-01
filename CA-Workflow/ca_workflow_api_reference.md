# CA-Workflow REST API Reference

**Version:** `v1.0.0`  
**Base URL:** `http://localhost:5000/api`  
**Production Base URL:** `https://api.caworkflow.com/api`  
**Content-Type:** `application/json` (unless specified otherwise for file uploads)  
**Last Updated:** March 23, 2026

---

## Overview

The **CA-Workflow API** powers a cloud-based workflow management platform built for Chartered Accountancy (CA) firms. It enables secure document exchange, thread-based client communication with read receipts, automated multi-channel notifications (Email, WhatsApp, SMS), payment collection via PhonePe PG, subscription billing via Razorpay, and dual authentication for CA-Admins and Clients.

This reference covers authentication, role-based access control (RBAC), all core endpoints, subscription plans, payment processing, and standard error handling.

---

## Table of Contents

1. [Authentication & Authorization](#authentication--authorization)
2. [System Endpoints](#system-endpoints)
3. [Authentication Endpoints](#authentication-endpoints)
4. [Firm Management](#firm-management)
5. [Client Management](#client-management)
6. [Document Management](#document-management)
7. [Thread & Message Communication](#thread--message-communication)
8. [Payment Processing](#payment-processing)
9. [Subscription Management](#subscription-management)
10. [Error Handling](#error-handling)
11. [File Upload Specifications](#file-upload-specifications)
12. [Payment Specifications](#payment-specifications)
13. [Subscription Plans](#subscription-plans)

---

## Authentication & Authorization

CA-Workflow uses **dual authentication** backed by JSON Web Tokens (JWT) and Role-Based Access Control (RBAC):

| Role | Authentication Method | Access Scope |
| :--- | :--- | :--- |
| **CA-Admin** | Email + Password OR Google OAuth 2.0 | Full access to firm data, client workspaces, document approvals, billing, subscriptions, and firm settings. |
| **Client** | User ID + Password (JWT) | Scoped access to assigned document threads, file uploads, payments, and invoices. |

Include your JWT access token in the `Authorization` header for all protected endpoints:

```http
Authorization: Bearer <your_jwt_token>
```

> **Note:** Access tokens expire after **60 minutes**. Use the `/auth/refresh` endpoint to obtain a new token without re-authenticating.

### Authorization Matrix

| Endpoint | CA-Admin | Client |
|----------|----------|--------|
| POST /auth/register | ✅ Public | ❌ No |
| POST /auth/login | ✅ Email | ✅ User ID |
| POST /auth/google | ✅ Yes | ❌ No |
| POST /firms/complete-profile | ✅ Yes | ❌ No |
| POST /clients | ✅ Yes | ❌ No |
| GET /clients | ✅ Yes | ❌ No |
| POST /documents/upload | ✅ Yes | ❌ No |
| GET /documents/client/:id | ✅ All firm | ✅ Own only |
| POST /threads | ✅ Yes | ✅ Yes |
| GET /threads | ✅ Yes | ✅ Yes |
| POST /threads/:threadId/messages | ✅ Yes | ✅ Yes |
| POST /payments/initiate-order | ❌ No | ✅ Yes |
| POST /subscriptions/upgrade-firm | ✅ Yes | ❌ No |

---

## System Endpoints

### Health Check

Returns backend process, database, and websocket health information.

```http
GET /health
```

#### Example Response (`200 OK`)

```json
{
  "status": "OK",
  "timestamp": "2026-03-23T12:00:00.000Z",
  "server": {
    "startTime": "2026-03-23T10:00:00.000Z",
    "uptime": "7200s",
    "uptimeFormatted": "2h 0m 0s"
  },
  "database": {
    "status": "Connected",
    "host": "cluster0.mongodb.net"
  },
  "websocket": {
    "totalConnections": 12,
    "onlineUsers": 8,
    "rooms": 23
  },
  "process": {
    "memoryUsage": "145.32 MB",
    "nodeVersion": "v24.4.0"
  }
}
```

---

## Authentication Endpoints

Base path: `/api/auth`

---

### 1. Register CA-Admin

Register a new CA-Admin account. **Free Starter subscription plan is automatically activated.**

```http
POST /auth/register
```

#### Request Body

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `email` | `string` | Yes | Valid email address. |
| `password` | `string` | Yes | Minimum 6 characters. |
| `name` | `string` | Yes | Full name of the CA-Admin. |

#### Example Request

```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@firm.com",
    "password": "password123",
    "name": "John Doe"
  }'
```

#### Example Response (`201 Created`)

```json
{
  "success": true,
  "message": "User registered successfully with Free plan. Please check your email to verify your account.",
  "data": {
    "user": {
      "_id": "665f1a2b9c8d1e0012a34b56",
      "email": "admin@firm.com",
      "name": "John Doe",
      "role": "CA-Admin",
      "isEmailVerified": false
    },
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

---

### 2. Login

Dual login system: CA-Admins login with **email**, Clients login with **User ID**.

```http
POST /auth/login
```

#### CA-Admin Request

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `email` | `string` | Yes | Registered email address. |
| `password` | `string` | Yes | Account password. |

#### Client Request

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `userId` | `string` | Yes | Firm-assigned User ID (e.g., `CA-CLT-001`). |
| `password` | `string` | Yes | Auto-generated password sent to client email. |

#### Example CA-Admin Request

```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@firm.com",
    "password": "password123"
  }'
```

#### Example Client Request

```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "userId": "CA-CLT-001",
    "password": "aB3$xY9#mK"
  }'
```

#### Example Response (`200 OK`)

```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "user": {
      "_id": "665f1a2b9c8d1e0012a34b56",
      "email": "admin@firm.com",
      "name": "John Doe",
      "role": "CA-Admin",
      "isEmailVerified": true
    },
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

---

### 3. Google OAuth Login

CA-Admin only. Authenticates using Google OAuth 2.0 via Firebase.

```http
POST /auth/google
```

#### Request Body

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `idToken` | `string` | Yes | Firebase ID token from Google OAuth. |

#### Example Response (`200 OK`)

```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "user": {
      "_id": "665f1a2b9c8d1e0012a34b56",
      "email": "admin@firm.com",
      "name": "John Doe",
      "role": "CA-Admin",
      "firebaseUid": "firebase_uid_here",
      "photoURL": "https://lh3.googleusercontent.com/..."
    },
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

---

### 4. Refresh Access Token

Obtain a new access token using a valid refresh token.

```http
POST /auth/refresh
```

#### Request Body

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `refreshToken` | `string` | Yes | Valid refresh token. |

#### Example Response (`200 OK`)

```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

---

### 5. Get Current User

Get authenticated user details.

```http
GET /auth/me
```

**Required Role:** `CA-Admin` or `Client`

#### Example Response (`200 OK`)

```json
{
  "success": true,
  "data": {
    "user": {
      "_id": "665f1a2b9c8d1e0012a34b56",
      "email": "admin@firm.com",
      "name": "John Doe",
      "role": "CA-Admin",
      "isEmailVerified": true,
      "profileCompleted": true
    }
  }
}
```

---

### 6. Other Auth Endpoints

- **POST** `/auth/logout` - Logout user
- **GET** `/auth/verify-email/:token` - Verify email address
- **POST** `/auth/resend-verification` - Resend verification email
- **POST** `/auth/forgot-password` - Request password reset
- **POST** `/auth/reset-password/:token` - Reset password
- **POST** `/auth/change-password` - Change password (requires current password)
- **DELETE** `/auth/delete-account` - Soft delete account (CA-Admin only)

---

## Firm Management

Base path: `/api/firms`

---

### 1. Complete Firm Profile

Complete firm profile after registration (CA-Admin only).

```http
POST /firms/complete-profile
```

**Required Role:** `CA-Admin`  
**Content-Type:** `multipart/form-data`

#### Form Parameters

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `firmName` | `string` | Yes | Name of the CA firm. |
| `officialEmail` | `string` | Yes | Official firm email. |
| `contactNumber` | `string` | Yes | Firm contact number. |
| `address` | `JSON string` | No | Firm address object. |
| `gstin` | `string` | No | GST Identification Number. |
| `pan` | `string` | No | PAN card number. |
| `primaryServices` | `JSON array` | No | Array of primary services. |
| `firmLogo` | `file` | No | Firm logo image. |
| `profilePhoto` | `file` | No | CA-Admin profile photo. |

#### Example Response (`201 Created`)

```json
{
  "success": true,
  "message": "Firm profile completed successfully",
  "data": {
    "firm": {
      "_id": "665f1a2b9c8d1e0012a34b57",
      "firmName": "ABC & Associates",
      "officialEmail": "contact@abcfirm.com",
      "adminId": "665f1a2b9c8d1e0012a34b56",
      "isActive": true,
      "setupCompleted": true
    }
  }
}
```

---

### 2. Get My Firm

Get current firm details (CA-Admin only).

```http
GET /firms/my-firm
```

**Required Role:** `CA-Admin`

#### Example Response (`200 OK`)

```json
{
  "success": true,
  "data": {
    "firm": {
      "_id": "665f1a2b9c8d1e0012a34b57",
      "firmName": "ABC & Associates",
      "officialEmail": "contact@abcfirm.com",
      "contactNumber": "+91-9876543210",
      "address": {
        "street": "123 Business Park",
        "city": "Mumbai",
        "state": "Maharashtra",
        "pinCode": "400001"
      },
      "gstin": "27AABCU9603R1ZM",
      "pan": "AABCU9603R",
      "primaryServices": ["GST Filing", "Income Tax", "Audit"],
      "subscription": {
        "planId": "plan_ca_flow_free",
        "status": "active"
      }
    }
  }
}
```

---

### 3. Other Firm Endpoints

- **PUT** `/firms/:id` - Update firm details
- **PUT** `/firms/update-profile` - Update admin profile
- **DELETE** `/firms/:id` - Deactivate firm
- **GET** `/firms/:id` - Get firm by ID

---

## Client Management

Base path: `/api/clients`

---

### 1. Create Client

Create a new client and automatically generate user account credentials.

```http
POST /clients
```

**Required Role:** `CA-Admin`

#### Request Body

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `companyName` | `string` | Yes | Client company name. |
| `email` | `string` | Yes | Client email address. |
| `phoneNumber` | `string` | Yes | Client phone number. |
| `companyType` | `string` | Yes | One of: `Proprietorship`, `Partnership`, `Pvt. Ltd.`, `LLP`, `Public Ltd.`, `NGO`. |
| `address` | `object` | No | Address object with `street`, `city`, `state`, `pinCode`. |
| `gstin` | `string` | No | GST Identification Number. |
| `pan` | `string` | No | PAN card number. |

#### Example Request

```bash
curl -X POST http://localhost:5000/api/clients \
  -H "Authorization: Bearer <your_jwt_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "companyName": "XYZ Corporation",
    "email": "contact@xyz.com",
    "phoneNumber": "+91-9876543210",
    "companyType": "Pvt. Ltd.",
    "address": {
      "street": "456 Business Park",
      "city": "Delhi",
      "state": "Delhi",
      "pinCode": "110001"
    },
    "gstin": "07AABCU9603R1ZM",
    "pan": "AABCU9603R"
  }'
```

#### Example Response (`201 Created`)

```json
{
  "success": true,
  "message": "Client added successfully. User account created and credentials sent to client email.",
  "data": {
    "client": {
      "_id": "665f1a2b9c8d1e0012a34b58",
      "userId": "CA-CLT-001",
      "companyName": "XYZ Corporation",
      "email": "contact@xyz.com",
      "phoneNumber": "+91-9876543210",
      "companyType": "Pvt. Ltd.",
      "accountCreated": true,
      "credentials": {
        "userId": "CA-CLT-001",
        "password": "aB3$xY9#mK"
      }
    }
  }
}
```

---

### 2. List All Clients

Get all clients for the firm (CA-Admin only).

```http
GET /clients
```

**Required Role:** `CA-Admin`

#### Example Response (`200 OK`)

```json
{
  "success": true,
  "data": {
    "clients": [
      {
        "_id": "665f1a2b9c8d1e0012a34b58",
        "userId": "CA-CLT-001",
        "companyName": "XYZ Corporation",
        "email": "contact@xyz.com",
        "phoneNumber": "+91-9876543210",
        "companyType": "Pvt. Ltd.",
        "isActive": true,
        "accountCreated": true,
        "createdAt": "2026-03-23T10:00:00.000Z"
      }
    ]
  }
}
```

---

### 3. Other Client Endpoints

- **GET** `/clients/:id` - Get client details
- **PUT** `/clients/:id` - Update client
- **DELETE** `/clients/:id` - Deactivate client
- **POST** `/clients/:id/resend-credentials` - Resend login credentials
- **POST** `/clients/:id/create-account` - Create user account for existing client

---

## Document Management

Base path: `/api/documents`

---

### 1. Upload Documents

Upload one or multiple documents (CA-Admin only). Max 20 files per request.

```http
POST /documents/upload
```

**Required Role:** `CA-Admin`  
**Content-Type:** `multipart/form-data`

#### Form Parameters

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `documents` | `file[]` | Yes | One or more files (max 20 files, 100MB each). |
| `clientId` | `string` | Yes | Client ID for document association. |
| `category` | `string` | Yes | One of: `GST_Filings`, `Income_Tax`, `Audit_Reports`, `Financial_Statements`, `Miscellaneous`. |
| `description` | `string` | No | Document description. |
| `tags` | `string` | No | Comma-separated tags. |
| `financialYear` | `string` | No | Financial year (e.g., `2023-24`). |
| `month` | `string` | No | Month name. |
| `requiresPayment` | `boolean` | No | Whether document requires payment for access. |
| `paymentAmount` | `number` | No | Payment amount in paise (e.g., `50000` for ₹500). |
| `paymentDescription` | `string` | No | Payment description. |

#### Example Response (`201 Created`)

```json
{
  "success": true,
  "message": "Successfully uploaded 2 document(s)",
  "data": {
    "documents": [
      {
        "_id": "665f1a2b9c8d1e0012a34b59",
        "fileName": "GSTR1_April2024.pdf",
        "fileSize": 1048576,
        "mimeType": "application/pdf",
        "cloudinaryUrl": "https://res.cloudinary.com/caworkflow/raw/upload/v1740000000/GSTR1_April2024.pdf",
        "category": "GST_Filings",
        "clientId": "665f1a2b9c8d1e0012a34b58",
        "uploadedBy": "665f1a2b9c8d1e0012a34b56",
        "requiresPayment": false,
        "createdAt": "2024-11-29T10:30:00.000Z"
      }
    ]
  }
}
```

---

### 2. Set Payment Requirement

Set or update payment requirement for documents (CA-Admin only).

```http
PUT /documents/set-payment-requirement
```

**Required Role:** `CA-Admin`

#### Request Body

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `documentIds` | `string[]` | Yes | Array of document IDs. |
| `requiresPayment` | `boolean` | Yes | Whether payment is required. |
| `paymentAmount` | `number` | Conditional | Required if `requiresPayment` is true. Amount in paise. |
| `paymentDescription` | `string` | No | Payment description. |

#### Example Response (`200 OK`)

```json
{
  "success": true,
  "message": "Payment requirement updated for 2 document(s)",
  "data": {
    "updatedCount": 2
  }
}
```

---

### 3. Get Client Documents

Get all documents for a specific client.

```http
GET /documents/client/:id
```

**Required Role:** `CA-Admin` (all firm clients) or `Client` (own documents only)

#### Example Response (`200 OK`)

```json
{
  "success": true,
  "data": {
    "documents": [
      {
        "_id": "665f1a2b9c8d1e0012a34b59",
        "fileName": "GSTR1_April2024.pdf",
        "category": "GST_Filings",
        "fileSize": 1048576,
        "cloudinaryUrl": "https://res.cloudinary.com/caworkflow/...",
        "requiresPayment": false,
        "isPaid": false,
        "createdAt": "2024-11-29T10:30:00.000Z"
      }
    ]
  }
}
```

---

### 4. Other Document Endpoints

- **GET** `/documents/client/:id/locked` - Get locked (payment-required) documents
- **GET** `/documents/client/:id/paid` - Get paid documents
- **GET** `/documents/client/:id/category/:category` - Get documents by category
- **GET** `/documents/client/:id/structure` - Get folder structure
- **GET** `/documents/search` - Search documents
- **GET** `/documents/:id` - Get single document
- **GET** `/documents/:id/access` - Check document access
- **PUT** `/documents/:id` - Update document metadata
- **DELETE** `/documents/:id` - Soft delete document
- **DELETE** `/documents/:id/permanent` - Permanently delete document
- **GET** `/documents/categories` - Get all categories

---

## Thread & Message Communication

Base path: `/api/threads`

Threads represent conversations between CA firms and clients. Messages are nested within threads.

---

### 1. Create Thread

Create a new conversation thread (CA-Admin & Client).

```http
POST /threads
```

**Required Role:** `CA-Admin` or `Client`

#### Request Body

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `subject` | `string` | Yes | Thread subject. |
| `serviceType` | `string` | Yes | Service type. |
| `clientId` | `string` | Conditional | Required for CA-Admin, auto-filled for Client. |
| `message` | `string` | Yes | Initial message content. |
| `priority` | `string` | No | One of: `normal`, `high`, `urgent`. Default: `normal`. |
| `deadline` | `date` | No | Deadline for thread resolution. |

#### Example Response (`201 Created`)

```json
{
  "success": true,
  "message": "Thread created successfully",
  "data": {
    "thread": {
      "_id": "thr_98a7b6c5",
      "threadNumber": "THR-2026-00001",
      "subject": "GST Return Filing - Q3",
      "serviceType": "GST Return",
      "status": "open",
      "priority": "high",
      "clientId": "665f1a2b9c8d1e0012a34b58",
      "initiatedBy": "CA-Admin",
      "createdAt": "2026-05-14T09:00:00Z"
    },
    "message": {
      "_id": "msg_5512c89d",
      "content": "Please share the purchase/sales registers.",
      "senderRole": "CA-Admin",
      "createdAt": "2026-05-14T09:00:00Z"
    }
  }
}
```

---

### 2. List Threads

List threads with filters and pagination.

```http
GET /threads
```

**Required Role:** `CA-Admin` or `Client`

#### Query Parameters

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `page` | `number` | Page number. Default: `1`. |
| `limit` | `number` | Items per page. Default: `20`. |
| `status` | `string` | Filter by status: `open`, `pending-client`, `pending-ca`, `resolved`, `closed`. |
| `serviceType` | `string` | Filter by service type. |
| `priority` | `string` | Filter by priority. |
| `clientId` | `string` | Filter by client (CA-Admin only). |
| `search` | `string` | Search in subject. |
| `sortBy` | `string` | Sort field. Default: `lastMessage.createdAt`. |
| `sortOrder` | `string` | `asc` or `desc`. Default: `desc`. |

#### Example Response (`200 OK`)

```json
{
  "success": true,
  "data": {
    "threads": [
      {
        "_id": "thr_98a7b6c5",
        "threadNumber": "THR-2026-00001",
        "subject": "GST Return Filing - Q3",
        "status": "open",
        "priority": "high",
        "unreadCountCA": 0,
        "unreadCountClient": 1,
        "lastMessage": {
          "content": "Documents shared",
          "senderRole": "Client",
          "createdAt": "2026-05-14T10:00:00Z"
        }
      }
    ],
    "pagination": {
      "total": 15,
      "page": 1,
      "limit": 20,
      "pages": 1
    }
  }
}
```

---

### 3. Get Thread with Messages

Get a single thread with its messages.

```http
GET /threads/:id
```

**Required Role:** `CA-Admin` or `Client`

#### Query Parameters

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `messagePage` | `number` | Message page. Default: `1`. |
| `messageLimit` | `number` | Messages per page. Default: `50`. |

#### Example Response (`200 OK`)

```json
{
  "success": true,
  "data": {
    "thread": {
      "_id": "thr_98a7b6c5",
      "threadNumber": "THR-2026-00001",
      "subject": "GST Return Filing - Q3",
      "status": "open",
      "priority": "high"
    },
    "messages": [
      {
        "_id": "msg_5512c89d",
        "content": "Please share the purchase/sales registers.",
        "senderRole": "CA-Admin",
        "attachments": [],
        "readAt": "2026-05-14T09:30:00Z",
        "createdAt": "2026-05-14T09:00:00Z"
      }
    ]
  }
}
```

---

### 4. Send Message

Send a message in a thread.

```http
POST /threads/:threadId/messages
```

**Required Role:** `CA-Admin` or `Client`

#### Request Body

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `content` | `string` | Yes | Message content (1-2000 characters). |
| `attachments` | `string[]` | No | Array of document IDs to attach. |

#### Example Response (`201 Created`)

```json
{
  "success": true,
  "data": {
    "message": {
      "_id": "msg_7741a2b3",
      "threadId": "thr_98a7b6c5",
      "content": "Documents uploaded.",
      "senderRole": "Client",
      "attachments": ["doc_7741a2b3"],
      "createdAt": "2026-05-14T11:05:40Z"
    }
  }
}
```

---

### 5. Other Thread & Message Endpoints

**Thread Management:**
- **GET** `/threads/stats` - Get thread statistics (CA-Admin only)
- **PUT** `/threads/:id` - Update thread details (CA-Admin only)
- **PUT** `/threads/:id/resolve` - Resolve thread (CA-Admin only)
- **PUT** `/threads/:id/close` - Close thread (CA-Admin only)
- **PUT** `/threads/:id/reopen` - Reopen thread (CA-Admin only)
- **DELETE** `/threads/:id` - Delete thread (CA-Admin only)

**Message Management:**
- **GET** `/threads/:threadId/messages` - Get all messages
- **GET** `/threads/:threadId/messages/pending-payments` - Get pending payment messages
- **PUT** `/threads/:threadId/messages/:messageId` - Edit message (before read)
- **DELETE** `/threads/:threadId/messages/:messageId` - Delete message (before read)
- **PUT** `/threads/:threadId/messages/:messageId/read` - Mark message as read
- **PUT** `/threads/:threadId/messages/:messageId/payment-complete` - Mark payment complete (CA-Admin)
- **PUT** `/threads/:threadId/messages/:messageId/waive-payment` - Waive payment (CA-Admin)

---

## Payment Processing

Base path: `/api/payments`

CA-Workflow uses **PhonePe PG** for client payment collection (UPI-only) and **Razorpay** for CA-Admin subscription billing.

---

### 1. Initiate Client Payment Order

Create or reuse a PhonePe PG web checkout order for a payment-required chat message. **Client only**.

```http
POST /payments/initiate-order
```

**Required Role:** `Client`

#### Request Body

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `threadId` | `string` | Yes | Thread ID containing the message. |
| `messageId` | `string` | Yes | Message ID requiring payment. |

#### Example Request

```bash
curl -X POST http://localhost:5000/api/payments/initiate-order \
  -H "Authorization: Bearer <client_access_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "threadId": "thr_98a7b6c5",
    "messageId": "msg_5512c89d"
  }'
```

#### Example Response (`201 Created`)

```json
{
  "success": true,
  "message": "Payment initiated successfully",
  "data": {
    "payment": {
      "_id": "pay_7741a2b3",
      "paymentType": "chat-message",
      "amount": 100000,
      "currency": "INR",
      "status": "pending",
      "paymentGateway": "phonepe",
      "phonepeMerchantOrderId": "CAWF_pay_7741a2b3_1740000000_abc123",
      "phonepeOrderId": "OMO123456789"
    },
    "phonepeOrder": {
      "merchantOrderId": "CAWF_pay_7741a2b3_1740000000_abc123",
      "orderId": "OMO123456789",
      "redirectUrl": "https://mercury-uat.phonepe.com/transact/pg?token=abc123xyz",
      "amount": 100000,
      "currency": "INR",
      "expiresAt": "2026-06-13T10:30:00.000Z",
      "paymentModeConfig": {
        "version": "V2",
        "enabledPaymentModes": [
          { "type": "UPI" }
        ]
      }
    }
  }
}
```

> **Note:** PhonePe checkout is **UPI-only**. Cards, net banking, wallets, and other methods are not enabled.

---

### 2. Verify Payment

Synchronize PhonePe payment status after browser redirect or client polling. The server fetches authoritative status from PhonePe.

```http
POST /payments/verify
```

**Public endpoint** (no authentication required, but recommended to include).

#### Request Body

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `paymentId` | `string` | Yes* | Payment ID. |
| `merchantOrderId` | `string` | Yes* | PhonePe merchant order ID (alternative to `paymentId`). |

*Either `paymentId` or `merchantOrderId` is required.

#### Example Response (`200 OK`)

```json
{
  "success": true,
  "message": "Payment verified successfully",
  "data": {
    "payment": {
      "_id": "pay_7741a2b3",
      "status": "paid",
      "paidAt": "2024-11-29T10:30:00.000Z",
      "paymentGateway": "phonepe",
      "paymentMethod": "UPI",
      "phonepeTransactionId": "TXN123456789"
    }
  }
}
```

---

### 3. PhonePe Webhook

PhonePe server-to-server webhook for payment status updates.

```http
POST /payments/phonepe/webhook
```

**Webhook only** (called by PhonePe servers, not clients).

---

### 4. PhonePe Browser Redirect

PhonePe browser redirect handler after payment completion.

```http
GET /payments/phonepe/redirect
POST /payments/phonepe/redirect
```

**Redirect handler** (called by PhonePe after payment).

---

### 5. Razorpay Subscription Webhook

Razorpay webhook for CA-Admin subscription lifecycle events.

```http
POST /payments/webhook
```

**Webhook only** (called by Razorpay servers).

---

### 6. Other Payment Endpoints

- **GET** `/payments` - Get all payments (CA-Admin only)
- **GET** `/payments/:id` - Get payment details
- **GET** `/payments/client/my-payments` - Get client payments (Client only)

---

## Subscription Management

Base path: `/api/subscriptions`

CA-Workflow operates on a **2-Tier Freemium Model** with promotional pricing.

---

### 1. Get All Plans

Get all active subscription plans (Public endpoint).

```http
GET /subscriptions/plans
```

**Public endpoint** (no authentication required).

> **Note:** Only **Pro plan variants** are returned. Starter (Free) plan is not stored in database.

#### Example Response (`200 OK`)

```json
{
  "success": true,
  "data": {
    "plans": [
      {
        "_id": "665f1a2b9c8d1e0012a34b5a",
        "planName": "Monthly",
        "planDescription": "Ideal for growing CA firms",
        "amount": 24900,
        "originalAmount": 34900,
        "discount": 29,
        "currency": "INR",
        "billingPeriod": "monthly",
        "features": [
          "Up to 200 clients",
          "1000 documents per month",
          "1000 payments per month",
          "Email, WhatsApp & SMS notifications",
          "Priority support"
        ],
        "maxClients": 200,
        "maxStorage": 50,
        "maxUsers": -1,
        "isActive": true,
        "isPopular": false
      },
      {
        "_id": "665f1a2b9c8d1e0012a34b5b",
        "planName": "Quarterly",
        "planDescription": "Save more with quarterly billing",
        "amount": 64900,
        "originalAmount": 99900,
        "discount": 35,
        "billingPeriod": "quarterly",
        "features": [
          "Up to 200 clients",
          "1000 documents per month",
          "1000 payments per month",
          "Email, WhatsApp & SMS notifications",
          "Priority support",
          "Save ₹350 per quarter"
        ],
        "maxClients": 200,
        "maxStorage": 50,
        "maxUsers": -1,
        "isActive": true,
        "isPopular": true
      }
    ]
  }
}
```

---

### 2. Get Current Firm Subscription

Get the current active subscription for the CA-Admin's firm.

```http
GET /subscriptions/firm/current
```

**Required Role:** `CA-Admin`

#### Example Response (`200 OK`)

```json
{
  "success": true,
  "data": {
    "subscription": {
      "_id": "pay_7741a2b3",
      "paymentType": "subscription",
      "firmId": "665f1a2b9c8d1e0012a34b57",
      "planId": {
        "_id": "665f1a2b9c8d1e0012a34b5a",
        "planName": "Monthly",
        "amount": 24900,
        "billingPeriod": "monthly",
        "features": [
          "Up to 200 clients",
          "1000 documents per month",
          "1000 payments per month",
          "Email, WhatsApp & SMS notifications",
          "Priority support"
        ],
        "maxClients": 200,
        "maxStorage": 50,
        "maxUsers": -1
      },
      "amount": 24900,
      "status": "paid",
      "subscriptionStatus": "active",
      "subscriptionStartAt": "2024-11-29T00:00:00.000Z",
      "nextBillingDate": "2024-12-29T00:00:00.000Z",
      "paidAt": "2024-11-29T10:00:00.000Z"
    }
  }
}
```

---

### 3. Upgrade Firm Subscription

Upgrade firm subscription from Free to Pro (CA-Admin only).

```http
POST /subscriptions/upgrade-firm
```

**Required Role:** `CA-Admin`

#### Request Body

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `planId` | `string` | Yes | Pro plan ID (from `/subscriptions/plans`). |
| `startAt` | `date` | No | Subscription start date. Default: immediate. |
| `totalCount` | `number` | No | Total billing cycles. Default: `12`. |

#### Example Response (`201 Created`)

```json
{
  "success": true,
  "message": "Firm subscription upgrade initiated. Please complete the first payment to activate automatic recurring billing.",
  "data": {
    "payment": {
      "_id": "pay_7741a2b4",
      "paymentType": "subscription",
      "firmId": "665f1a2b9c8d1e0012a34b57",
      "planId": {
        "_id": "665f1a2b9c8d1e0012a34b5a",
        "planName": "Monthly"
      },
      "amount": 24900,
      "subscriptionStatus": "created",
      "totalCount": 12,
      "paidCount": 0,
      "remainingCount": 12,
      "subscriptionStartAt": "2024-12-01T00:00:00.000Z",
      "nextBillingDate": "2025-01-01T00:00:00.000Z"
    },
    "subscription": {
      "id": "sub_xxx123456789",
      "status": "created",
      "short_url": "https://rzp.io/i/xxx123",
      "total_count": 12,
      "paid_count": 0,
      "remaining_count": 12
    }
  }
}
```

> **Note:** CA-Admin must complete the first payment via Razorpay checkout link to activate automatic recurring billing.

---

### 4. Other Subscription Endpoints

- **GET** `/subscriptions/plans/:id` - Get single plan details
- **GET** `/subscriptions/:id` - Get subscription details (CA-Admin)
- **POST** `/subscriptions/:id/cancel` - Cancel subscription (CA-Admin)
- **POST** `/subscriptions/:id/pause` - Pause subscription (CA-Admin)
- **POST** `/subscriptions/:id/resume` - Resume subscription (CA-Admin)

---

## Error Handling

All API errors follow a consistent JSON structure for programmatic handling.

### Error Response Format

```json
{
  "success": false,
  "status": "fail",
  "message": "Error description",
  "error": {
    "code": "ERROR_CODE",
    "details": "Additional error context"
  }
}
```

### Standard HTTP Status Codes

| HTTP Status | Error Code | Description |
| :--- | :--- | :--- |
| `400 Bad Request` | `VALIDATION_ERROR` | Missing required fields or invalid parameter types. |
| `401 Unauthorized` | `INVALID_TOKEN` | Missing, malformed, or expired JWT token. |
| `403 Forbidden` | `FORBIDDEN_ROLE` | Authenticated user lacks RBAC permissions for this resource. |
| `404 Not Found` | `RESOURCE_NOT_FOUND` | The requested thread, document, client, or payment does not exist. |
| `409 Conflict` | `DUPLICATE_ENTRY` | Resource already exists (e.g., duplicate email or client ID). |
| `413 Payload Too Large` | `FILE_TOO_LARGE` | Uploaded file exceeds the `100 MB` limit. |
| `429 Too Many Requests` | `RATE_LIMIT_EXCEEDED` | Client exceeded request rate limits. Retry after the `Retry-After` header duration. |
| `500 Internal Server Error` | `INTERNAL_ERROR` | Unexpected server error. Include error details when contacting support. |

---

## File Upload Specifications

**Supported File Types:**
- **Images:** JPG, JPEG, PNG, GIF, SVG, WebP
- **Documents:** PDF, DOC, DOCX, XLS, XLSX, PPT, PPTX
- **Text:** TXT, RTF, CSV
- **Compressed:** ZIP, RAR, 7Z

**Upload Limits:**
- Max file size: **100 MB per file**
- Max files per upload: **20 files**

**Storage:** Cloudinary (cloud storage with CDN)

---

## Payment Specifications

**Currency:** `INR` (Indian Rupees)  
**Amount Format:** Paise (₹100 = 10000 paise)  
**GST:** 18% (automatically applied)

### Client Payment Collection
- **Gateway:** PhonePe PG
- **Environment:** UAT (Test Mode) / Production
- **Payment Methods:** UPI only
- **Redirect Flow:** Web checkout with browser redirect

### CA-Admin Subscription Payments
- **Gateway:** Razorpay
- **Payment Methods:** Cards, UPI, Net Banking, Wallets
- **Billing:** Automatic recurring subscription billing

---

## Subscription Plans

### 2-Tier Freemium Model

| Plan | Price | Clients | Documents/Month | Payments/Month | Storage | Notifications |
|------|-------|---------|-----------------|----------------|---------|---------------|
| **Starter (Free)** | ₹0 | 10 | 50 | 50 | 1 GB | Email only |
| **Pro (Monthly)** | ₹249/month (₹349 - 29% OFF) | 200 | 1000 | 1000 | 50 GB | Email, WhatsApp, SMS |
| **Pro (Quarterly)** | ₹649/3 months (₹999 - 35% OFF) | 200 | 1000 | 1000 | 50 GB | Email, WhatsApp, SMS |
| **Pro (Half-Yearly)** | ₹999/6 months (₹1999 - 50% OFF) | 200 | 1000 | 1000 | 50 GB | Email, WhatsApp, SMS |

### Key Features by Plan

#### Starter Plan (Free)
- ✅ Up to 10 clients (total capacity)
- ✅ 50 documents per month
- ✅ 50 payments per month
- ✅ 1 GB storage
- ✅ Email notifications only
- ✅ Basic support
- ✅ Dashboard access
- ✅ Client portal access
- ✅ **Auto-activated on registration**

#### Pro Plan (Paid)
- ✅ Up to 200 clients (total capacity)
- ✅ 1000 documents per month
- ✅ 1000 payments per month
- ✅ 50 GB storage
- ✅ **Email, WhatsApp & SMS notifications**
- ✅ Priority support
- ✅ Dashboard access
- ✅ Client portal access
- ✅ Analytics dashboard
- ✅ Unlimited users

---

## Best Practices

1. **Always include Authorization header** for protected routes
2. **Handle token expiration** with refresh token flow (`/auth/refresh`)
3. **Validate input** on client-side before API calls
4. **Use pagination** for large datasets (threads, documents, clients)
5. **Implement retry logic** for failed requests (especially payments)
6. **Cache responses** where appropriate (subscription plans, firm details)
7. **Show upload progress** for file uploads
8. **Handle errors gracefully** with user-friendly messages
9. **Verify payment status** using `/payments/verify` after PhonePe redirect
10. **Use webhooks** for real-time payment status updates

---

## Related Documentation

For more details, see:
- [Setup Guide](./docs/getting-started/setup.md)
- [System Architecture](./docs/architecture/system-architecture.md)
- [Subscription Plan Specification](./docs/product/subscriptions/plan-specification.md)
- [PhonePe Client Payment Collection](./docs/integrations/phonepe/client-payment-collection.md)
- [Notification System Guide](./docs/product/notifications/system-guide.md)
- [Documentation Hub](./docs/README.md)

---

**Last Updated:** March 23, 2026  
**API Version:** 1.0.0  
**Status:** ✅ Production Ready
