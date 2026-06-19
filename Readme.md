💰 Expense Tracker — Finance Dashboard App

A full-stack Expense Tracker & Finance Dashboard built with the MERN Stack (MongoDB, Express.js, React.js, Node.js). Track your income and expenses, categorize transactions, and visualize your spending patterns with interactive charts — all in a clean, responsive dashboard.

🔗 Live Demo: trackerexpense-frontend.onrender.com


📌 Overview

This project is a production-ready financial tracking application that allows users to manage their personal finances efficiently. It combines a secure RESTful backend with a modern, responsive React frontend to deliver real-time insights into spending habits through daily, weekly, and monthly reports.


✨ Features


➕ Add, Edit & Delete income and expense transactions
🏷️ Category-based financial tracking (Food, Rent, Travel, Salary, etc.)
📊 Interactive Finance Dashboard with data visualization
📅 Daily, Weekly & Monthly Reports
📈 Charts & Graphs for spending analysis
🔐 Secure RESTful APIs with authentication
💻 Responsive UI built with Tailwind CSS
🏗️ Scalable full-stack architecture



🛠️ Tech Stack

Frontend


React.js
Tailwind CSS
Chart.js / Recharts (data visualization)


Backend


Node.js
Express.js
RESTful API architecture


Database


MongoDB (Mongoose ORM)


Other Tools


JWT Authentication
Git & GitHub
Render (Deployment)



🏗️ Project Architecture

expense-tracker/
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/     # Reusable UI components
│   │   ├── pages/          # Dashboard, Login, Reports, etc.
│   │   ├── context/        # State management
│   │   └── utils/          # Helper functions
│   └── package.json
│
├── server/                 # Node + Express backend
│   ├── controllers/        # Business logic
│   ├── models/             # MongoDB schemas
│   ├── routes/             # API endpoints
│   ├── middleware/         # Auth & error handling
│   └── package.json
│
└── README.md


⚙️ Installation & Setup

Prerequisites


Node.js (v16+)
MongoDB (local or Atlas)
npm or yarn


1. Clone the repository

bashgit clone https://github.com/your-username/expense-tracker.git
cd expense-tracker

2. Setup the Backend

bashcd server
npm install

Create a .env file in the server directory:

envPORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key

Start the backend server:

bashnpm run dev

3. Setup the Frontend

bashcd client
npm install

Create a .env file in the client directory:

envVITE_API_BASE_URL=http://localhost:5000/api

Start the frontend:

bashnpm run dev

4. Open in Browser

Visit http://localhost:5173 (or the port shown in your terminal).


📡 API Endpoints

MethodEndpointDescriptionPOST/api/auth/registerRegister a new userPOST/api/auth/loginLogin and receive JWT tokenGET/api/transactionsGet all transactionsPOST/api/transactionsAdd a new transactionPUT/api/transactions/:idUpdate a transactionDELETE/api/transactions/:idDelete a transactionGET/api/reports/dailyGet daily reportGET/api/reports/weeklyGet weekly reportGET/api/reports/monthlyGet monthly report


🖼️ Screenshots


Add screenshots or GIFs of your dashboard, transaction list, and charts here.




🚀 Future Enhancements


 Export reports as PDF/CSV
 Multi-currency support
 Budget planning & alerts
 Dark mode
 Recurring transactions



🤝 Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request.


Fork the repository
Create your feature branch (git checkout -b feature/AmazingFeature)
Commit your changes (git commit -m 'Add some AmazingFeature')
Push to the branch (git push origin feature/AmazingFeature)
Open a Pull Request



📄 License

This project is licensed under the MIT License — feel free to use it for learning, portfolio, or production purposes.


👤 Author

Naman Nagpal


GitHub: @yourusername
LinkedIn: your-profile



⭐ If you found this project helpful, give it a star on GitHub!