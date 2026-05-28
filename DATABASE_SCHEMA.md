# Database Schema - Gallery263

## What This Document Explains

This shows how data is organized and stored in Gallery263's database (Firebase/Firestore).

Think of it like:
- A library's filing system
- A spreadsheet with rows and columns
- A phonebook organizing contacts

---

## SIMPLE EXPLANATION: What Is Firestore?

**Firestore** is a database in the cloud (on the internet) where we store all our information:
- User profiles
- Works/artworks
- Comments
- Collections
- etc.

**Why Cloud?**
- We don't need a physical server
- Automatic backups
- Works anywhere in the world
- Scales automatically

---

## DATABASE STRUCTURE

### TABLE 1: USERS

**What it stores**: Information about people who sign up

```
Collection: users
├─ Document ID: [Firebase UID - unique identifier]
│  ├─ email: "creator@example.com"
│  ├─ username: "tafadzwa_designs"
│  ├─ displayName: "Tafadzwa"
│  ├─ bio: "Fashion designer inspired by African textiles"
│  ├─ profileImage: "https://storage.firebase.com/profile.jpg"
│  ├─ role: "creator" (or "visitor")
│  ├─ disciplines: ["Fashion", "Photography"]
│  ├─ createdAt: 2026-05-28 10:30:00
│  ├─ updatedAt: 2026-05-28 10:30:00
│  ├─ isVerified: false
│  ├─ socialLinks: {
│  │  ├─ instagram: "@tafadzwa_designs"
│  │  ├─ website: "www.tafadzwadesigns.com"
│  │}
│  └─ stats: {
│     ├─ totalViews: 1234
│     ├─ totalLikes: 456
│     └─ worksCount: 12
│  }
```

---

### TABLE 2: WORKS

**What it stores**: Information about creative works

```
Collection: works
├─ Document ID: [Unique ID for each work]
│  ├─ creatorId: [Reference to user ID]
│  ├─ title: "Sustainable Fashion Collection 2026"
│  ├─ description: "A collection using recycled materials..."
│  ├─ category: "Fashion"
│  ├─ images: [
│  │  {url: "https://storage.firebase.com/img1.jpg", alt: "Model in dress"},
│  │  {url: "https://storage.firebase.com/img2.jpg", alt: "Close-up fabric"}
│  │]
│  ├─ tags: ["#ZimDesigner", "#Sustainable", "#Fashion"]
│  ├─ createdAt: 2026-05-20 14:30:00
│  ├─ visibility: "public" (or "private", "draft")
│  ├─ stats: {
│  │  ├─ views: 345
│  │  ├─ likes: 78
│  │  └─ comments: 12
│  │}
│  └─ metadata: {
│     ├─ type: "Lookbook"
│     ├─ medium: "Photography"
│  }
```

---

### TABLE 3: LIKES

**What it stores**: Which user liked which work

```
Collection: likes
├─ Document ID: [Unique ID]
│  ├─ userId: [Reference to user ID]
│  ├─ workId: [Reference to work ID]
│  └─ createdAt: 2026-05-27 15:45:00
```

---

### TABLE 4: COMMENTS

**What it stores**: Comments people leave on works (PRIVATE)

```
Collection: comments
├─ Document ID: [Unique ID]
│  ├─ userId: [Reference to user ID]
│  ├─ workId: [Reference to work ID]
│  ├─ text: "This design is amazing!"
│  ├─ createdAt: 2026-05-27 16:00:00
│  └─ replies: [
│     {
│       userId: [creator's ID],
│       text: "Thank you so much!",
│       createdAt: 2026-05-27 16:15:00
│     }
│  ]
```

**Important**: Comments are PRIVATE, not displayed on work publicly.

---

### TABLE 5: COLLECTIONS

**What it stores**: Groups of works that visitors save

```
Collection: collections
├─ Document ID: [Unique ID]
│  ├─ userId: [Reference to user ID]
│  ├─ name: "Fashion I Love"
│  ├─ description: "Collections of sustainable fashion"
│  ├─ works: [
│  │  "work_id_1",
│  │  "work_id_2",
│  │  "work_id_3"
│  │]
│  ├─ isPublic: true (or false)
│  ├─ createdAt: 2026-05-27 10:00:00
│  └─ updatedAt: 2026-05-27 10:00:00
```

---

## DATA RELATIONSHIPS

```
USERS
  ├─ Creates many WORKS
  │   ├─ Receives many LIKES
  │   ├─ Receives many COMMENTS
  │   └─ Added to many COLLECTIONS
  │
  ├─ Makes many LIKES
  ├─ Makes many COMMENTS
  └─ Creates many COLLECTIONS

WORKS
  ├─ Created by one USER
  ├─ Receives LIKES from many USERS
  ├─ Receives COMMENTS from many USERS
  └─ Added to many COLLECTIONS

COLLECTIONS
  └─ Contains many WORKS
      └─ Created by one USER
```

---

## FIREBASE SECURITY RULES

**Basic Rules** (MVP):
- Anyone can READ public works
- Only logged-in users can CREATE works
- Only the creator can UPDATE/DELETE their own works
- Only logged-in users can LIKE/COMMENT
- Users can only update their own profile
- Comments are private (not visible publicly)

---

**Gallery263: Culture in Motion 🇿🇼✨**
