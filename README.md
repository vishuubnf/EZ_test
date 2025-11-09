# EZ Labs Assignment - Front-End Intern Test

A responsive single-page web application built with Next.js 14, featuring a contact form integrated with the EZ Labs API.

## Features

- ✅ Fully responsive design (mobile, tablet, desktop)
- ✅ Contact form with front-end validation
- ✅ API integration with error handling
- ✅ Success message display on form submission
- ✅ Smooth animations and transitions
- ✅ Clean and modular code structure

## Tech Stack

- **Framework**: Next.js 14 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Deployment**: Vercel-ready

## Getting Started

### Prerequisites

- Node.js 18+ installed
- npm or yarn package manager

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd <project-directory>
```

2. Install dependencies:
```bash
npm install
```

3. Run the development server:
```bash
npm run dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser

## Project Structure

```
├── app/
│   ├── globals.css       # Global styles
│   ├── layout.tsx        # Root layout
│   └── page.tsx          # Home page
├── components/
│   └── ContactForm.tsx   # Contact form component
├── public/               # Static assets
└── package.json          # Dependencies
```

## API Integration

The contact form submits to:
- **Endpoint**: `https://vernanbackend.ezlab.in/api/contact-us/`
- **Method**: POST
- **Content-Type**: application/json

### Request Format
```json
{
  "name": "Test user",
  "email": "testuser@gmail.com",
  "phone": "908765498",
  "message": "This is a message"
}
```

### Response Format (200)
```json
{
  "id": 49,
  "name": "Test user",
  "email": "testuser@gmail.com",
  "phone": "908765498",
  "message": "This is a message",
  "created_at": "2025-10-10T05:27:59.371578Z",
  "updated_at": "2025-10-10T05:27:59.371598Z"
}
```

## Form Validation

- All fields are required
- Email format validation
- Real-time error display
- Prevents empty submissions

## Deployment

### Vercel

1. Push your code to GitHub
2. Import your repository in Vercel
3. Vercel will auto-detect Next.js and configure settings
4. Click Deploy

### Build for Production

```bash
npm run build
npm start
```

## Testing the API

A Postman collection is included in the repository (`postman_collection.json`). Import it into Postman to test the API endpoint.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

This project is created for the EZ Labs Front-End Intern assignment.

