# MedZaim Home Hub - Real Estate Application

A modern, full-featured real estate application built with React, TypeScript, and Supabase. This application provides a comprehensive platform for browsing properties, managing listings, and connecting with real estate professionals.

## 🚀 Features

### Core Functionality
- **Property Browsing**: Browse through a curated selection of premium properties
- **Advanced Search**: Filter properties by location, type, price range, and bedrooms
- **Property Details**: Comprehensive property information with image galleries
- **Responsive Design**: Fully responsive design that works on all devices
- **Real-time Data**: Connected to Supabase for real-time property data

### User Features
- **Favorites System**: Save and manage favorite properties with local storage
- **Property Search**: Advanced filtering and search capabilities
- **Contact Forms**: Integrated contact forms for property inquiries
- **Mortgage Calculator**: Interactive mortgage payment calculator
- **Property Sharing**: Share properties via social media or copy links

### Admin Features
- **Property Management**: Full CRUD operations for property listings
- **Admin Dashboard**: Comprehensive admin panel for managing properties
- **Bulk Operations**: Add, edit, and delete multiple properties
- **Real-time Updates**: Changes reflect immediately across the application

### Technical Features
- **TypeScript**: Full type safety throughout the application
- **Modern UI**: Built with shadcn/ui components and Tailwind CSS
- **State Management**: Efficient state management with React hooks
- **Database Integration**: Supabase backend with real-time capabilities
- **Performance Optimized**: Fast loading and smooth interactions

## 🛠️ Technology Stack

- **Frontend**: React 18, TypeScript, Vite
- **UI Components**: shadcn/ui, Tailwind CSS
- **Backend**: Supabase (PostgreSQL, Auth, Storage)
- **State Management**: React Hooks, Context API
- **Routing**: React Router DOM
- **Icons**: Lucide React
- **Forms**: React Hook Form with Zod validation

## 📦 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd medzaim-home-hub
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   Create a `.env` file in the root directory:
   ```env
   VITE_SUPABASE_URL=your_supabase_url
   VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

4. **Set up the database**
   - Create a Supabase project
   - Run the migration in `supabase/migrations/20250830184817_eee5738a-cce3-4270-b8e7-969f1cd0a07d.sql`
   - This will create the properties table with sample data

5. **Start the development server**
   ```bash
   npm run dev
   ```

## 🗄️ Database Schema

The application uses a single `properties` table with the following structure:

```sql
CREATE TABLE properties (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title TEXT NOT NULL,
  description TEXT,
  price DECIMAL(12,2) NOT NULL,
  property_type TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'available',
  bedrooms INTEGER,
  bathrooms DECIMAL(3,1),
  square_feet INTEGER,
  lot_size INTEGER,
  year_built INTEGER,
  address TEXT NOT NULL,
  city TEXT NOT NULL,
  state TEXT NOT NULL,
  zip_code TEXT,
  latitude DECIMAL(10,8),
  longitude DECIMAL(11,8),
  image_url TEXT,
  gallery_urls TEXT[],
  features TEXT[],
  agent_name TEXT,
  agent_email TEXT,
  agent_phone TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT now(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);
```

## 🎨 Design System

The application uses a custom design system with the following color palette:

- **Navy**: `hsl(223 47% 11%)` - Primary brand color
- **Gold**: `hsl(45 93% 47%)` - Accent color
- **Gray**: `hsl(215 16% 47%)` - Text color
- **Light Gray**: `hsl(210 17% 93%)` - Background color

## 📱 Pages & Routes

- `/` - Home page with hero section and featured properties
- `/property/:id` - Individual property details page
- `/favorites` - User's saved favorite properties
- `/admin` - Admin panel for property management

## 🔧 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## 🚀 Deployment

The application can be deployed to any static hosting service:

1. **Build the application**
   ```bash
   npm run build
   ```

2. **Deploy the `dist` folder** to your preferred hosting service:
   - Vercel
   - Netlify
   - GitHub Pages
   - AWS S3
   - Firebase Hosting

## 🔒 Security

- Row Level Security (RLS) enabled on Supabase
- Public read access for properties
- Authenticated users can create/update properties
- Input validation and sanitization

## 📈 Performance

- Optimized bundle size with code splitting
- Lazy loading for images
- Efficient state management
- Minimal re-renders with React.memo
- Optimized database queries

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Support

For support, please contact:
- Email: info@medzaimagency.com
- Phone: (555) 123-REAL

## 🎯 Roadmap

- [ ] User authentication and profiles
- [ ] Advanced property analytics
- [ ] Virtual tour integration
- [ ] Mobile app development
- [ ] Multi-language support
- [ ] Advanced search filters
- [ ] Property comparison tool
- [ ] Email notifications
- [ ] Payment integration
- [ ] Agent dashboard

---

Built with ❤️ by the MedZaim Agency team
