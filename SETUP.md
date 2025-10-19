# Easily Job Portal - Setup Instructions

## Quick Setup (Windows)

1. **Install Dependencies**
   ```powershell
   npm install
   ```

2. **Setup Environment Variables**
   ```powershell
   Copy-Item .env.example .env
   ```
   
   Then edit `.env` file and update the SESSION_SECRET value.

3. **Create Upload Directory** (if it doesn't exist)
   ```powershell
   New-Item -ItemType Directory -Path "public\resume" -Force
   ```

4. **Start the Application**
   
   For development:
   ```powershell
   npm run dev
   ```
   
   For production:
   ```powershell
   npm start
   ```

5. **Open in Browser**
   Navigate to: http://localhost:3400

## Environment Variables to Configure

Edit the `.env` file and set:
- `SESSION_SECRET`: A strong secret key for session management
- `PORT`: Port number (default: 3400)
- `NODE_ENV`: Environment (development/production)

## Default Test Data

The application comes with sample job listings to help you get started quickly.

## Need Help?

Check the README.md file for detailed documentation and troubleshooting.