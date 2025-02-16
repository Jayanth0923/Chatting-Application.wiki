Welcome to the Chatting-Application wiki!

# Chat Application with Firebase Authentication 

## Overview
This project is a real-time chat application built using React.js, HTML, and CSS, with Firebase integration for authentication, database, and storage. Users can sign in using their email and password, chat with others, upload profile pictures, and set unique usernames.

## Features
- Secure authentication powered by Firebase Authentication
- Real-time chat functionality
- Profile picture upload
- Unique username support
- Google Firebase security and storage
- Cloud database connectivity

## Technologies Used
- **Frontend:** React.js, HTML, CSS
- **Backend:** Firebase (Authentication, Firestore Database, Storage)

## Setup Instructions
### Prerequisites
- Node.js and npm installed
- Firebase account set up

### Steps to Run Locally
1. Clone the repository:
   ```sh
   git clone https://github.com/yourusername/chat-app.git
   ```
2. Navigate to the project directory:
   ```sh
   cd chat-app
   ```
3. Install dependencies:
   ```sh
   npm install
   ```
4. Set up Firebase:
   - Go to [[Firebase Console](https://console.firebase.google.com/)](https://console.firebase.google.com/)
   - Create a new project
   - Enable Authentication (Email/Password sign-in)
   - Create a Firestore database and set up Storage
   - Copy Firebase configuration and paste it into a new file `firebaseConfig.js` in the `src` folder:
   ```js
   import { initializeApp } from "firebase/app";
   import { getAuth } from "firebase/auth";
   import { getFirestore } from "firebase/firestore";
   import { getStorage } from "firebase/storage";

   const firebaseConfig = {
       apiKey: "YOUR_API_KEY",
       authDomain: "YOUR_PROJECT.firebaseapp.com",
       projectId: "YOUR_PROJECT_ID",
       storageBucket: "YOUR_PROJECT.appspot.com",
       messagingSenderId: "YOUR_SENDER_ID",
       appId: "YOUR_APP_ID"
   };

   const app = initializeApp(firebaseConfig);
   export const auth = getAuth(app);
   export const db = getFirestore(app);
   export const storage = getStorage(app);
   ```
5. Start the application:
   ```sh
   npm start
   ```
6. Open `http://localhost:3000` in your browser to access the chat application.

## Deployment
To deploy the application, use Firebase Hosting or another hosting provider.

## Contributing
Contributions are welcome! Please fork the repository and submit a pull request with improvements.

## License
This project is licensed under the MIT License.