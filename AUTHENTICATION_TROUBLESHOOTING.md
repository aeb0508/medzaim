# Authentication Troubleshooting Guide

## "Failed to create user: Database error creating new user"

This error typically occurs when there are issues with database triggers or constraints on the `auth.users` table.

## 🔧 **Quick Fix**

Run this SQL in your Supabase SQL Editor:

```sql
-- Fix the auth trigger function by adding security definer
-- This resolves the "Database error creating new user" issue

-- Drop the existing trigger and function
DROP TRIGGER IF EXISTS on_auth_user_created ON auth.users;
DROP FUNCTION IF EXISTS public.handle_new_user();

-- Recreate the function with security definer
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS TRIGGER
LANGUAGE plpgsql
SECURITY DEFINER SET search_path = ''
AS $$
BEGIN
  INSERT INTO public.profiles (id, full_name, avatar_url)
  VALUES (new.id, new.raw_user_meta_data->>'full_name', new.raw_user_meta_data->>'avatar_url');
  RETURN new;
END;
$$;

-- Recreate the trigger
CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE PROCEDURE public.handle_new_user();

-- Grant necessary permissions
GRANT EXECUTE ON FUNCTION public.handle_new_user() TO supabase_auth_admin;
```

## 🔍 **Root Cause**

The error occurs because:

1. **Missing Security Definer**: The trigger function `handle_new_user()` was created without the `SECURITY DEFINER` modifier
2. **Permission Issues**: The `supabase_auth_admin` role doesn't have permission to insert into the `public.profiles` table
3. **Transaction Conflicts**: The trigger runs in the same transaction as user creation, so any error blocks the entire signup

## 🛠️ **Step-by-Step Resolution**

### **Step 1: Check for Triggers**
1. Go to Supabase Dashboard → Database → Triggers
2. Look for any triggers on the `auth.users` table
3. Note the function names associated with these triggers

### **Step 2: Fix Trigger Functions**
For each trigger function, ensure it has:
- `SECURITY DEFINER` modifier
- Proper error handling
- Correct permissions

### **Step 3: Test User Creation**
1. Go to Authentication → Users
2. Click "Add User"
3. Try creating a user with:
   - Email: `admin@medzaimagency.com`
   - Password: `admin123`

### **Step 4: Check Logs**
If the error persists:
1. Go to Logs → Auth Logs
2. Look for detailed error messages
3. Check Postgres Logs for database-level errors

## 🚨 **Common Issues & Solutions**

### **Issue 1: Missing Profiles Table**
If you don't have a `profiles` table, create it first:

```sql
-- Create profiles table
CREATE TABLE IF NOT EXISTS public.profiles (
  id uuid NOT NULL REFERENCES auth.users ON DELETE CASCADE,
  full_name text,
  avatar_url text,
  PRIMARY KEY (id)
);

-- Enable RLS
ALTER TABLE public.profiles ENABLE ROW LEVEL SECURITY;

-- Create policies
CREATE POLICY "Public profiles are viewable by everyone." 
  ON profiles FOR SELECT USING (true);

CREATE POLICY "Users can update own profile." 
  ON profiles FOR UPDATE USING (auth.uid() = id);
```

### **Issue 2: Constraint Violations**
Check for foreign key constraints that might be blocking user creation:

```sql
-- Check for constraints on auth.users
SELECT 
  tc.constraint_name, 
  tc.table_name, 
  kcu.column_name, 
  ccu.table_name AS foreign_table_name,
  ccu.column_name AS foreign_column_name 
FROM 
  information_schema.table_constraints AS tc 
  JOIN information_schema.key_column_usage AS kcu
    ON tc.constraint_name = kcu.constraint_name
  JOIN information_schema.constraint_column_usage AS ccu
    ON ccu.constraint_name = tc.constraint_name
WHERE tc.table_name = 'users' AND tc.table_schema = 'auth';
```

### **Issue 3: Storage Ownership**
If the user owns storage objects, you can't delete them:

```sql
-- Check for storage objects owned by the user
SELECT * FROM storage.objects WHERE owner = 'user-uuid-here';
```

## 🔒 **Security Best Practices**

### **For Production**
1. **Enable Email Confirmations**: Go to Authentication → Settings → Enable email confirmations
2. **Use Strong Passwords**: Enforce password policies
3. **Rate Limiting**: Implement rate limiting for signup attempts
4. **Audit Logs**: Monitor authentication logs regularly

### **For Development**
1. **Disable Email Confirmations**: For easier testing
2. **Use Test Credentials**: Keep demo credentials for development
3. **Monitor Logs**: Check logs frequently during development

## 📋 **Complete Setup Checklist**

- [ ] Supabase Auth is enabled
- [ ] Profiles table exists with proper RLS policies
- [ ] Trigger function has `SECURITY DEFINER`
- [ ] Admin user can be created successfully
- [ ] Login functionality works
- [ ] Admin dashboard is accessible
- [ ] Logout functionality works

## 🆘 **Still Having Issues?**

If the problem persists:

1. **Check Supabase Status**: Visit https://status.supabase.com
2. **Review Documentation**: https://supabase.com/docs/guides/auth
3. **Community Support**: https://github.com/supabase/supabase/discussions
4. **Contact Support**: If you're on a paid plan

## 🔄 **Alternative Solutions**

### **Option 1: Remove Triggers Temporarily**
```sql
-- Remove all triggers on auth.users
DROP TRIGGER IF EXISTS on_auth_user_created ON auth.users;
```

### **Option 2: Use Edge Functions**
Instead of database triggers, use Edge Functions for user management:

```typescript
// supabase/functions/handle-user-signup/index.ts
import { serve } from "https://deno.land/std@0.168.0/http/server.ts"
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2'

serve(async (req) => {
  const supabase = createClient(
    Deno.env.get('SUPABASE_URL') ?? '',
    Deno.env.get('SUPABASE_SERVICE_ROLE_KEY') ?? ''
  )

  const { user } = await req.json()

  // Handle user signup logic here
  const { error } = await supabase
    .from('profiles')
    .insert([
      {
        id: user.id,
        full_name: user.user_metadata?.full_name,
        avatar_url: user.user_metadata?.avatar_url
      }
    ])

  return new Response(
    JSON.stringify({ success: !error }),
    { headers: { "Content-Type": "application/json" } },
  )
})
```

This approach avoids database trigger issues entirely.
