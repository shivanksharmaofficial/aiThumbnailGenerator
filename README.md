# AI Thumbnail Builder

An AI-powered web application for generating custom YouTube thumbnails. This project allows users to create professional-looking thumbnails with various styles, aspect ratios, and color schemes using Google's Gemini AI.

## Features

- **AI-Powered Generation**: Generate thumbnails using Google's Gemini AI
- **Multiple Styles**: Choose from various design styles and themes
- **Aspect Ratio Options**: Support for different YouTube thumbnail formats
- **Color Scheme Selection**: Customize colors to match your brand
- **User Authentication**: Secure login and user management
- **Generation History**: View and manage your previously generated thumbnails
- **Responsive Design**: Works seamlessly on desktop and mobile devices

## Tech Stack

### Frontend
- **React 19** - Modern React with hooks
- **TypeScript** - Type-safe JavaScript
- **Vite** - Fast build tool and dev server
- **Tailwind CSS** - Utility-first CSS framework
- **Motion** - Animation library for smooth interactions
- **Lenis** - Smooth scrolling library
- **Axios** - HTTP client for API calls

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web framework
- **TypeScript** - Type-safe server code
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB object modeling
- **Google GenAI** - AI-powered image generation
- **Cloudinary** - Image hosting and management
- **bcrypt** - Password hashing
- **express-session** - Session management

## Prerequisites

Before running this application, make sure you have the following installed:

- **Node.js** (version 18 or higher)
- **npm** or **yarn**
- **MongoDB** (local or cloud instance)
- **Git**

## Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/shivanksharmaofficial/aiThumbnailGenerator.git
   cd aiThumbnailGenerator
   ```

2. **Install client dependencies:**
   ```bash
   cd client
   npm install
   ```

3. **Install server dependencies:**
   ```bash
   cd ../server
   npm install
   ```

4. **Set up environment variables:**

   Create a `.env` file in the `server` directory with the following variables:
   ```env
   MONGODB_URI=your_mongodb_connection_string
   GEMINI_API_KEY=your_google_gemini_api_key
   SESSION_SECRETKEY=your_session_secret_key
   PORT=3000
   CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
   CLOUDINARY_API_KEY=your_cloudinary_api_key
   CLOUDINARY_API_SECRET=your_cloudinary_api_secret
   ```

   For the client, create a `.env` file in the `client` directory:
   ```env
   VITE_SERVER_URL=http://localhost:3000
   ```

## Usage

1. **Start the backend server:**
   ```bash
   cd server
   npm run server
   ```
   The server will start on `http://localhost:3000`

2. **Start the frontend development server:**
   ```bash
   cd client
   npm run dev
   ```
   The client will start on `http://localhost:5173`

3. **Open your browser and navigate to `http://localhost:5173`**

## API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout

### Thumbnails
- `POST /api/thumbnail/generate` - Generate a new thumbnail
- `GET /api/thumbnail/history` - Get user's thumbnail history

### User
- `GET /api/user/profile` - Get user profile
- `PUT /api/user/profile` - Update user profile

## Project Structure

```
aiThumbnailGenerator/
├── client/                 # Frontend React application
│   ├── public/            # Static assets
│   ├── src/
│   │   ├── components/    # Reusable React components
│   │   ├── pages/         # Page components
│   │   ├── sections/      # Section components
│   │   ├── configs/       # API configuration
│   │   ├── context/       # React context providers
│   │   ├── data/          # Static data files
│   │   └── assets/        # Asset imports
│   └── package.json
├── server/                 # Backend Node.js application
│   ├── config/            # Configuration files
│   ├── controllers/       # Route controllers
│   ├── middlewares/       # Express middlewares
│   ├── models/            # MongoDB models
│   ├── routes/            # API routes
│   └── package.json
└── README.md
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Google Gemini AI for image generation capabilities
- Cloudinary for image hosting
- The open-source community for the amazing libraries used

## Support

If you have any questions or need help, please open an issue on GitHub or contact the maintainers.