# How to Start the Server

## Quick Start

1. Open PowerShell or Command Prompt in this directory:
   ```
   C:\Users\senga\Desktop\New folder
   ```

2. Run the development server:
   ```bash
   npm run dev
   ```

3. Wait for the compilation to finish. You should see:
   ```
   ▲ Next.js 14.x.x
   - Local:        http://localhost:3000
   - Ready in X seconds
   ```

4. Open your browser and go to: **http://localhost:3000**

## If Port 3000 is Already in Use

If you see an error about port 3000 being in use, you can:

1. Find and close the process using port 3000, OR
2. Run on a different port:
   ```bash
   npm run dev -- -p 3001
   ```
   Then open: **http://localhost:3001**

## Troubleshooting

If you see any errors:
- Make sure all dependencies are installed: `npm install`
- Check Node.js version (should be 18+): `node --version`
- Try clearing the cache: `rm -rf .next` then `npm run dev`

