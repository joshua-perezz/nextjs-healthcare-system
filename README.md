# Healthcare Management Platform

A comprehensive digital healthcare platform that enables patients to manage their medical journey from appointment booking to prescription fulfillment. Built with modern web technologies to provide a seamless healthcare experience.

## 🚀 Features

### Patient Management
- **Appointment Booking** - Schedule consultations with healthcare providers across multiple specialties
- **Medical Records** - Securely store and access medical history, prescriptions, and discharge summaries
- **Lab Tests** - Order diagnostic tests online and view results digitally
- **E-Pharmacy** - Purchase prescribed medications with home delivery options

### Healthcare Provider Tools
- **Schedule Management** - Manage appointment slots and availability
- **Patient Records** - Access and update patient medical information
- **Prescription Management** - Issue and track digital prescriptions

### Additional Capabilities
- **Payment Integration** - Secure online payment processing for consultations, tests, and medications
- **Notifications & Reminders** - Automated alerts for upcoming appointments and test schedules
- **Analytics Dashboard** - Track patient engagement and service utilization

## 🛠️ Tech Stack

### Frontend
- **Framework:** Next.js 12 (React 17)
- **Language:** TypeScript
- **UI Library:** Material-UI (MUI) v5
- **Styling:** Emotion CSS-in-JS
- **HTTP Client:** Axios
- **Rich Text Editor:** React Quill

### Backend
- **Database & API:** PocketBase (self-hosted BaaS)
- **Payment Gateway:** Razorpay

### Development Tools
- **Linting:** ESLint with Next.js configuration
- **Type Checking:** TypeScript
- **Package Manager:** npm

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- Node.js (v14.0 or higher)
- npm or yarn
- PocketBase binary (included in repository)

## 🔧 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd healthcare-aide
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure PocketBase**
   
   The PocketBase database files are located in `pb_data/`. The migrations in `pb_migrations/` define the database schema.

4. **Environment Setup**
   
   Create a `.env.local` file in the root directory and add necessary environment variables:
   ```env
   NEXT_PUBLIC_POCKETBASE_URL=http://127.0.0.1:8090
   NEXT_PUBLIC_RAZORPAY_KEY_ID=your_razorpay_key_id
   ```

## 🚀 Running the Application

### Development Mode

1. **Start PocketBase server**
   ```bash
   # Windows
   ./pocketbase.exe serve

   # Linux/macOS
   ./pocketbase serve
   ```
   The PocketBase admin UI will be available at `http://127.0.0.1:8090/_/`

2. **Start Next.js development server**
   ```bash
   npm run dev
   ```
   The application will be available at `http://localhost:3000`

### Production Build

```bash
npm run build
npm start
```

## 📁 Project Structure

```
├── components/          # React components
│   ├── Navbar.tsx
│   ├── Hero.tsx
│   ├── AppointmentsSection.tsx
│   ├── PaymentForm.tsx
│   └── ...
├── pages/              # Next.js pages and routing
│   ├── index.tsx
│   ├── appointment/
│   ├── medicines.tsx
│   ├── tests/
│   └── user/
├── public/             # Static assets
│   └── images/
├── src/                # Core utilities and theme
│   ├── theme.ts
│   └── globalStyles.css
├── types/              # TypeScript type definitions
├── pb_data/            # PocketBase database files
├── pb_migrations/      # Database schema migrations
└── package.json
```

## 🗄️ Database Schema

The application uses PocketBase with the following main collections:

- **users** - Patient and healthcare provider accounts
- **appointments** - Appointment bookings and scheduling
- **fields** - Medical specialties and departments
- **schedule** - Provider availability slots
- **medicines** - Medication catalog
- **cart** - Shopping cart for medicine orders
- **lab_test** - Available diagnostic tests
- **packages** - Test packages and bundles
- **medical_records** - Patient medical history and documents
- **payment** - Transaction records

## 🔐 Security Considerations

- Ensure PocketBase is properly configured with authentication rules
- Use environment variables for sensitive credentials
- Implement proper CORS settings for production
- Enable HTTPS in production environments
- Follow HIPAA/healthcare data compliance guidelines based on your region

## 🚀 Deployment

### Next.js Frontend
Deploy to Vercel, Netlify, or any Node.js hosting platform:

```bash
npm run build
```

### PocketBase Backend
Host PocketBase on a VPS or cloud provider with persistent storage:
- Ensure `pb_data/` directory is backed up regularly
- Set up reverse proxy (nginx/Apache) with SSL
- Configure firewall rules for port 8090

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- Material-UI for the component library
- PocketBase for the backend infrastructure
- Next.js team for the excellent framework

## 📧 Support

For support and queries, please open an issue in the GitHub repository.

---

**Note:** This application handles sensitive medical data. Ensure compliance with relevant healthcare data protection regulations (HIPAA, GDPR, etc.) in your jurisdiction before deploying to production.
