Explanation - discuss in detail the code and how it works and how you deployed it to GAE

✅ Project Summary

This is a full-stack image analysis application built for the assignment:
Tech Stack:

* Frontend: Vite + React + Tailwind CSS + Axios

* Backend: Node.js + Express + Google Vision API

* Deployment: Google App Engine (GAE)

How It Works：

1. Frontend (React)

UploadPage.tsx
* Lets users upload an image file.

* Shows a preview of the image.

* On “Analyze Image” button click, it sends the image to the backend:

<img width="1149" alt="Screenshot 2025-04-12 at 3 12 12 PM" src="https://github.com/user-attachments/assets/88877513-1527-4c5e-9a30-bdb61c17cddf" />

AnalyzeImage.tsx
* Receives label data (from Vision API) from backend.


* Displays results with label name and confidence % using animated progress bars.


2. Backend(Node.js+Express)
server.ts
* Sets up routes:

<img width="472" alt="Screenshot 2025-04-12 at 3 14 40 PM" src="https://github.com/user-attachments/assets/5943617c-c443-4c06-97b3-53a268248c46" />

* Serves the built React frontend

routes/vision.ts
* Uses multer to handle image uploads.
* Calls Google Cloud Vision API:
* Responds with JSON: { labels: [...] }


How to Deploy to Google App Engine：

Step 1: Create app.yaml

<img width="834" alt="Screenshot 2025-04-12 at 4 23 24 PM" src="https://github.com/user-attachments/assets/cd2f6be9-9501-49d0-9694-f5ed802f0a44" />


Step 2: Build the React App into Backend Directory

Edit vite.config.ts to build into the backend folder:

<img width="664" alt="Screenshot 2025-04-12 at 3 20 09 PM" src="https://github.com/user-attachments/assets/12260e9f-0a04-4df0-89f9-8df38037d965" />

Then run:

cd client

npm run build


Step 3: Deploy to GAE

cd server

gcloud app deploy


![Screenshot 2025-04-12 at 4 20 32 PM (2)](https://github.com/user-attachments/assets/d362cae0-043d-480f-a48c-f302081e05f9)


We will get a live URL like:

https://project2-454000.wl.r.appspot.com/






