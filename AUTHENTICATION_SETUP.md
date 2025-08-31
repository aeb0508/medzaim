# Authentication Setup Guide

## Setting Up Admin Authentication

To restrict access to the admin dashboard, you need to set up authentication in your Supabase project.

## Step 1: Enable Supabase Auth

1. **Go to your Supabase Dashboard**
   - Visit https://supabase.com/dashboard
   - Select your project

2. **Navigate to Authentication**
   - Click "Authentication" in the left sidebar
   - Click "Settings"

3. **Enable Email Auth**
   - Make sure "Enable email confirmations" is OFF (for demo purposes)
   - Save the settings

## Step 2: Create Admin User

1. **Go to Authentication > Users**
   - Click "Add User"

2. **Create the admin user**:
   - **Email**: `admin@medzaimagency.com`
   - **Password**: `admin123`
   - **Email Confirm**: Leave unchecked (for demo)

3. **Click "Create User"**

## Step 3: Update Database Policies

1. **Go to SQL Editor**
   - Click "SQL Editor" in the left sidebar
   - Create a new query

2. **Run this SQL**:
   ```sql
   -- Update RLS policies to require authentication for admin operations
   DROP POLICY IF EXISTS "Public can create properties" ON public.properties;
   DROP POLICY IF EXISTS "Public can update properties" ON public.properties;
   DROP POLICY IF EXISTS "Public can delete properties" ON public.properties;

   -- Create policies that require authentication
   CREATE POLICY "Authenticated users can create properties" 
   ON public.properties 
   FOR INSERT 
   WITH CHECK (auth.role() = 'authenticated');

   CREATE POLICY "Authenticated users can update properties" 
   ON public.properties 
   FOR UPDATE 
   USING (auth.role() = 'authenticated');

   CREATE POLICY "Authenticated users can delete properties" 
   ON public.properties 
   FOR DELETE 
   USING (auth.role() = 'authenticated');
   ```

3. **Click "Run"**

## Step 4: Test the Authentication

1. **Go to your application**: `http://localhost:8081/`
2. **Click "Get Started"** → Should redirect to login page
3. **Login with**:
   - Email: `admin@medzaimagency.com`
   - Password: `admin123`
4. **You should be redirected to the admin dashboard**

## How It Works

### **Before Authentication**
- Anyone can access `/admin` directly
- No security protection

### **After Authentication**
- `/admin` is protected by `ProtectedRoute` component
- Unauthenticated users are redirected to `/login`
- Only authenticated users can access admin features
- Header shows different options based on auth status

### **Authentication Flow**
1. **Unauthenticated User**:
   - "Get Started" → Login page
   - Can browse properties, use favorites
   - Cannot access admin dashboard

2. **Authenticated User**:
   - "Get Started" → Admin dashboard
   - Header shows user email and logout button
   - Full access to admin features

## Security Features

- ✅ **Protected Routes**: Admin dashboard requires authentication
- ✅ **Session Management**: Automatic session handling
- ✅ **Secure Logout**: Proper session cleanup
- ✅ **Database Security**: RLS policies require authentication
- ✅ **UI Feedback**: Different UI states for logged in/out users

## Customization

### **Change Admin Credentials**
1. Go to Supabase Dashboard > Authentication > Users
2. Edit the admin user or create a new one
3. Update the demo credentials in the login page

### **Add More Users**
1. Create additional users in Supabase Dashboard
2. They can all access the admin dashboard
3. Consider implementing role-based access for production

### **Production Security**
For production use:
- Enable email confirmations
- Use strong passwords
- Implement password reset functionality
- Add rate limiting
- Consider 2FA for admin accounts

## Troubleshooting

### **Login Fails**
- Check that the user exists in Supabase
- Verify email and password are correct
- Check browser console for errors

### **Admin Dashboard Not Accessible**
- Ensure RLS policies are updated
- Check that user is properly authenticated
- Verify the ProtectedRoute component is working

### **Session Issues**
- Clear browser storage and try again
- Check Supabase Auth settings
- Verify the AuthProvider is properly configured
