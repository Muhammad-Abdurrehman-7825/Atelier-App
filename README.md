
# Atelier 🎨📸

**A quieter place to share real moments.**  
No algorithmic noise or clutter—just full-frame photography, unhurried stories, and authentic snapshots from your community.


## 📖 Overview

**Atelier** is a minimalist photo-sharing web application designed specifically for artists and photographers. 

I built this project as part of my backend engineering learning journey with the MERN stack. Rather than building a bloated social network, I kept the product scope intentionally focused so I could dive deep into **cloud media management**, **REST API design**, and **database metadata modeling**.

> **Note on Development:** My primary engineering focus for this project was designing and building the backend architecture, API endpoints, and cloud storage pipeline from scratch. The React frontend interface was rapidly prototyped with AI assistance to consume and showcase the backend APIs.

---

## ✨ Features

* **Share Artwork & Photography:** Users can upload high-resolution images paired with thoughtful captions.
* **Distraction-Free Feed:** A clean, chronological feed displaying all community posts without likes, follower counts, or algorithmic ranking.
* **Cloud Media Pipeline:** Seamless file handling from client upload to cloud storage delivery via ImageKit.

---

## 🛠️ Tech Stack

* **Frontend:** React (bootstrapped with Vite)
* **Backend:** Node.js, Express.js
* **Database:** MongoDB Atlas (Mongoose)
* **Cloud Media Storage:** ImageKit
* **API Testing:** Postman

---

## ⚙️ How It Works (Architecture)

1. **Client Upload:** The user selects an image and writes a caption on the React frontend.
2. **Backend Processing:** The Express server receives the multipart form data and streams/uploads the image file directly to **ImageKit**.
3. **Metadata Persistence:** ImageKit returns the hosted image URL and file details, which are then saved alongside the user's caption in **MongoDB Atlas**.
4. **Feed Retrieval:** When the feed loads, the frontend fetches post metadata from MongoDB and renders the optimized images directly from ImageKit's CDN.

---

## 🚀 Getting Started (Local Setup)

Follow these steps to run the project locally on your machine.

### Prerequisites
* Node.js installed on your machine
* A [MongoDB Atlas](https://mongodb.com) account & connection URI
* An [ImageKit](https://imagekit.io) account (Public Key, Private Key, and URL Endpoint)

### 1. Clone the repository
```bash
git clone https://github.com/Muhammad-Abdurrehman-7825/Atelier-App

```

### 2. Backend Setup
Navigate to the backend folder, install dependencies, and configure your environment variables:
```bash
cd Backend
npm install
```
Create a `.env` file in the `backend` directory and add the following:
```env
PORT=5000
MONGODB_URI=your_mongodb_atlas_connection_string
IMAGEKIT_PUBLIC_KEY=your_imagekit_public_key
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
```
Start the backend server:
```bash
npm run dev
```

### 3. Frontend Setup
Open a new terminal, navigate to the frontend folder, and start the Vite development server:
```bash
cd frontend
npm install
npm run dev
```

---

## 🧠 Key Learnings

* Handling `multipart/form-data` in Express (e.g., using `multer`).
* Integrating third-party cloud storage SDKs (**ImageKit**) rather than storing heavy binary files directly in the database.
* Structuring MongoDB schemas to link cloud asset URLs with user-generated text metadata.
* Testing and debugging RESTful endpoints using **Postman**.

---

## 🔮 Future Improvements

* [ ] User authentication and artist profiles (JWT)
* [ ] Image tagging and category filtering (e.g., *Film, Digital, Sketch, Oil*)
* [ ] Image deletion (syncing database deletion with ImageKit storage cleanup)


