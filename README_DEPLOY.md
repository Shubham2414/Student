# Deploying Student Portal to Render

This guide explains how to deploy the Student Course Registration System to Render.

## Prerequisites

- A [Render](https://render.com) account.
- A [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) account (or another MongoDB provider).

## Setup Steps

1.  **Create a MongoDB Cluster**:
    - Go to MongoDB Atlas and create a free MO cluster.
    - Create a database user.
    - Click "Connect" -> "Drivers" to get your connection string (URI).
    - It will look like: `mongodb+srv://<user>:<password>@cluster0.abcde.mongodb.net/?retryWrites=true&w=majority`

2.  **Deploy on Render**:
    - Go to your Render Dashboard.
    - Click **New +** -> **Web Service**.
    - Connect your GitHub repository: `https://github.com/Shubham2414/Student.git`
    - Give it a name (e.g., `student-portal`).
    - **Environment Variables**: Add the following:
        - `MONGO_URI`: Paste your MongoDB connection string here.
        - `SESSION_SECRET`: Adding any long random string (or let Render generate one if using Blueprint).

3.  **Using Render Blueprint (Optional)**:
    - If you connected the repo, Render might detect `render.yaml`.
    - If so, it will ask you to approve the resources.
    - You will just need to input the `MONGO_URI` in the dashboard.

## Local Development

To run locally:
1.  Create a `.env` file in the root.
2.  Add:
    ```
    MONGO_URI=your_connection_string
    SESSION_SECRET=your_secret
    PORT=3000
    ```
3.  Run `npm install` and `npm start`.
