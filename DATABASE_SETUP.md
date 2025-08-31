# Database Setup Guide

## Fixing the "Failed to save property" Error

The error you're encountering is due to Row Level Security (RLS) policies that require authentication. To fix this, you need to apply the new migration that allows public access for admin functionality.

## Option 1: Using Supabase Dashboard (Recommended)

1. **Go to your Supabase project dashboard**
   - Visit https://supabase.com/dashboard
   - Select your project

2. **Navigate to the SQL Editor**
   - Click on "SQL Editor" in the left sidebar

3. **Run the following SQL commands**:
   ```sql
   -- Drop existing policies that require authentication
   DROP POLICY IF EXISTS "Authenticated users can create properties" ON public.properties;
   DROP POLICY IF EXISTS "Authenticated users can update properties" ON public.properties;

   -- Create new policies that allow public access for admin functionality
   CREATE POLICY "Public can create properties" 
   ON public.properties 
   FOR INSERT 
   WITH CHECK (true);

   CREATE POLICY "Public can update properties" 
   ON public.properties 
   FOR UPDATE 
   USING (true);

   CREATE POLICY "Public can delete properties" 
   ON public.properties 
   FOR DELETE 
   USING (true);
   ```

4. **Click "Run" to execute the commands**

## Option 2: Using Supabase CLI

If you have the Supabase CLI installed:

1. **Navigate to your project directory**
   ```bash
   cd medzaim-home-hub
   ```

2. **Apply the new migration**
   ```bash
   supabase db push
   ```

## Option 3: Manual Database Reset (If needed)

If the above doesn't work, you can reset the database:

1. **Go to Supabase Dashboard > Settings > Database**
2. **Click "Reset Database"**
3. **Run the complete migration file**:
   ```sql
   -- Copy and paste the entire content of:
   -- supabase/migrations/20250830184817_eee5738a-cce3-4270-b8e7-969f1cd0a07d.sql
   ```

## Verify the Fix

After applying the migration:

1. **Go to your application** (http://localhost:8081/admin)
2. **Try adding a new property**
3. **The operation should now succeed**

## Security Note

The updated policies allow public access for demo purposes. In a production environment, you should implement proper authentication and authorization:

- Use Supabase Auth for user management
- Implement role-based access control
- Add proper validation and sanitization
- Consider using service roles for admin operations

## Troubleshooting

If you still encounter issues:

1. **Check the browser console** for detailed error messages
2. **Verify your Supabase URL and API key** are correct
3. **Ensure the properties table exists** in your database
4. **Check that RLS is enabled** but with the correct policies

## Support

If you continue to have issues, please:
1. Check the browser console for error details
2. Verify your Supabase project settings
3. Ensure your environment variables are correctly set
