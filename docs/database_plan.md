### `plan.md`

// IMPORTED FROM PREVIOUS PLANNINGS (todo: simplify)

``````markdown
we want people to login and signup
people can make user accounts via github or google
users can fill out our interest form
users can fill out our registration form

we want to have admins
admins can upgrade users to be admins
admins can export user data as a csv file on the frontend

we want google analytics on the frontend

additional specifications:
we want to use supabase's postgres database to use as our db, and we want
to use supabase storage to store images and then use that url for table img values,
we want to use google and github oauth to create users (signup), and log them in, we
want to use jwts and http only cookies to maintain auth and permissions for
protected http routes

---

ROUTES

```js
// OAuth routes
POST   /auth/google          // Initiate Google OAuth
GET    /auth/google/callback // Google OAuth callback
POST   /auth/github          // Initiate GitHub OAuth  
GET    /auth/github/callback // GitHub OAuth callback
POST   /auth/logout          // Logout user
GET    /auth/me              // Get current user info

// Public hackathon info
GET    /hackathons           // List all hackathons
GET    /hackathons/:id       // Get specific hackathon details

// User profile
GET    /users/profile        // Get current user profile
PUT    /users/profile        // Update user profile
POST   /users/upload-resume  // Upload resume
GET    /users/resumes        // Get user's resumes
DELETE /users/resumes/:id    // Delete resume

// Form submissions
GET    /users/submissions                    // Get all user's submissions
POST   /hackathons/:id/interest             // Submit interest form
PUT    /hackathons/:id/interest             // Update interest form
GET    /hackathons/:id/interest             // Get user's interest form
DELETE /hackathons/:id/interest             // Delete interest form

POST   /hackathons/:id/register             // Submit registration
PUT    /hackathons/:id/register             // Update registration
GET    /hackathons/:id/register             // Get user's registration
DELETE /hackathons/:id/register             // Delete registration

POST   /hackathons/:id/speaker              // Apply as speaker
PUT    /hackathons/:id/speaker              // Update speaker application
GET    /hackathons/:id/speaker              // Get speaker application
DELETE /hackathons/:id/speaker              // Delete speaker application

POST   /hackathons/:id/mentor               // Apply as mentor
PUT    /hackathons/:id/mentor               // Update mentor application
GET    /hackathons/:id/mentor               // Get mentor application
DELETE /hackathons/:id/mentor               // Delete mentor application

POST   /hackathons/:id/judge                // Apply as judge
PUT    /hackathons/:id/judge                // Update judge application
GET    /hackathons/:id/judge                // Get judge application
DELETE /hackathons/:id/judge                // Delete judge application

// Hackathon management
POST   /admin/hackathons                    // Create hackathon
PUT    /admin/hackathons/:id                // Update hackathon
DELETE /admin/hackathons/:id                // Delete hackathon

// User management
GET    /admin/users                         // List all users
PUT    /admin/users/:id/approve             // Approve user registration
PUT    /admin/users/:id/confirm             // Confirm user registration
PUT    /admin/users/:id/role                // Change user role
DELETE /admin/users/:id                     // Delete user

// Submission management
GET    /admin/hackathons/:id/interest       // Get all interest forms
GET    /admin/hackathons/:id/registrations  // Get all registrations
GET    /admin/hackathons/:id/speakers       // Get all speaker applications
GET    /admin/hackathons/:id/mentors        // Get all mentor applications
GET    /admin/hackathons/:id/judges         // Get all judge applications

// Analytics & exports
GET    /admin/hackathons/:id/stats          // Get hackathon statistics
GET    /admin/hackathons/:id/export         // Export hackathon data (CSV)
GET    /admin/users/export                  // Export user data

POST   /upload/resume        // Resume upload with file validation
POST   /upload/profile-image // Profile image upload

GET    /health              // Health check
GET    /api/stats           // Public stats (participant count, etc.)
```
``````

### `z_database.md`

``````markdown
```sql
-- ENUM types
CREATE TYPE USER_ROLE AS ENUM ('admin', 'user');
CREATE TYPE HACKATHON_STATUS AS ENUM ('upcoming', 'active', 'completed', 'cancelled');

-- Hackathons table
CREATE TABLE hackathons (
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  start_date TIMESTAMP NOT NULL,
  end_date TIMESTAMP NOT NULL,
  registration_deadline TIMESTAMP,
  location VARCHAR(255),
  status HACKATHON_STATUS NOT NULL DEFAULT 'upcoming',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  
  CHECK (end_date > start_date),
  CHECK (registration_deadline IS NULL OR registration_deadline <= start_date)
);

-- Users table
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  first_name VARCHAR(255) NOT NULL,
  last_name VARCHAR(255) NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  google_id VARCHAR(255),
  github_id VARCHAR(255),
  role USER_ROLE NOT NULL DEFAULT 'user',
  registration_approved BOOLEAN DEFAULT FALSE,
  confirmed_registration BOOLEAN DEFAULT FALSE,
  profile_image_url TEXT DEFAULT 'https://placehold.co/1024x1024/png?text=User',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

  -- Require at least one OAuth provider
  CHECK (google_id IS NOT NULL OR github_id IS NOT NULL),
  -- Email format validation
  CHECK (email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$'),
  -- Ensure OAuth IDs are unique when provided
  UNIQUE (google_id),
  UNIQUE (github_id)
);

-- Interest form
CREATE TABLE hackathon_interest_form (
  id SERIAL PRIMARY KEY,
  user_id INT REFERENCES users(id) ON DELETE CASCADE,
  hackathon_id INT REFERENCES hackathons(id) ON DELETE CASCADE,
  interested_in_seeing TEXT,
  what_you_want_to_build TEXT,
  anything_else TEXT,
  submitted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  
  UNIQUE (user_id, hackathon_id)
);

-- Registration form
CREATE TABLE hackathon_registration_form (
  id SERIAL PRIMARY KEY,
  user_id INT REFERENCES users(id) ON DELETE CASCADE,
  hackathon_id INT REFERENCES hackathons(id) ON DELETE CASCADE,
  dietary_restrictions TEXT,
  emergency_contact_name VARCHAR(255),
  emergency_contact_phone VARCHAR(20),
  t_shirt_size VARCHAR(10),
  accessibility_needs TEXT,
  anything_else TEXT,
  submitted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  
  UNIQUE (user_id, hackathon_id)
);

-- Speaker interest form
CREATE TABLE speaker_interest_form (
  id SERIAL PRIMARY KEY,
  user_id INT REFERENCES users(id) ON DELETE CASCADE,
  hackathon_id INT REFERENCES hackathons(id) ON DELETE CASCADE,
  talk_title VARCHAR(255),
  talk_description TEXT,
  speaker_bio TEXT,
  experience_level VARCHAR(50),
  technical_requirements TEXT,
  submitted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  
  UNIQUE (user_id, hackathon_id)
);

-- Mentor interest form
CREATE TABLE mentor_interest_form (
  id SERIAL PRIMARY KEY,
  user_id INT REFERENCES users(id) ON DELETE CASCADE,
  hackathon_id INT REFERENCES hackathons(id) ON DELETE CASCADE,
  areas_of_expertise TEXT NOT NULL,
  years_of_experience INT,
  company VARCHAR(255),
  position VARCHAR(255),
  availability_hours TEXT,
  mentoring_experience TEXT,
  submitted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  
  UNIQUE (user_id, hackathon_id)
);

-- Judge interest form
CREATE TABLE judge_interest_form (
  id SERIAL PRIMARY KEY,
  user_id INT REFERENCES users(id) ON DELETE CASCADE,
  hackathon_id INT REFERENCES hackathons(id) ON DELETE CASCADE,
  judging_experience TEXT,
  technical_background TEXT,
  company VARCHAR(255),
  position VARCHAR(255),
  areas_of_interest TEXT,
  availability_times TEXT,
  submitted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  
  UNIQUE (user_id, hackathon_id)
);

-- Resumes
CREATE TABLE resumes (
  id SERIAL PRIMARY KEY,
  user_id INT REFERENCES users(id) ON DELETE CASCADE,
  pdf_url TEXT NOT NULL,
  filename VARCHAR(255),
  uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Auto-update timestamp function
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ language 'plpgsql';

-- Apply auto-update triggers
CREATE TRIGGER update_hackathons_updated_at 
  BEFORE UPDATE ON hackathons 
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_users_updated_at 
  BEFORE UPDATE ON users 
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_interest_form_updated_at 
  BEFORE UPDATE ON hackathon_interest_form 
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_registration_form_updated_at 
  BEFORE UPDATE ON hackathon_registration_form 
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_speaker_form_updated_at 
  BEFORE UPDATE ON speaker_interest_form 
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_mentor_form_updated_at 
  BEFORE UPDATE ON mentor_interest_form 
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_judge_form_updated_at 
  BEFORE UPDATE ON judge_interest_form 
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_resumes_updated_at 
  BEFORE UPDATE ON resumes 
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```





```sql
-- Performance indexes

-- Fast login & user targeting
CREATE UNIQUE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_google_id ON users(google_id) WHERE google_id IS NOT NULL;
CREATE INDEX idx_users_github_id ON users(github_id) WHERE github_id IS NOT NULL;

-- Fast boolean filters
CREATE INDEX idx_users_approved_confirmed
  ON users (registration_approved, confirmed_registration);

-- Fast recent queries
CREATE INDEX idx_users_created_at ON users(created_at);
CREATE INDEX idx_hackathons_status_dates ON hackathons(status, start_date, end_date);

-- Foreign key join helpers
CREATE INDEX idx_interest_user_hackathon ON hackathon_interest_form(user_id, hackathon_id);
CREATE INDEX idx_registration_user_hackathon ON hackathon_registration_form(user_id, hackathon_id);
CREATE INDEX idx_speaker_user_hackathon ON speaker_interest_form(user_id, hackathon_id);
CREATE INDEX idx_mentor_user_hackathon ON mentor_interest_form(user_id, hackathon_id);
CREATE INDEX idx_judge_user_hackathon ON judge_interest_form(user_id, hackathon_id);
CREATE INDEX idx_resumes_user_id ON resumes(user_id);

-- Hackathon-specific queries
CREATE INDEX idx_interest_hackathon ON hackathon_interest_form(hackathon_id);
CREATE INDEX idx_registration_hackathon ON hackathon_registration_form(hackathon_id);
CREATE INDEX idx_speaker_hackathon ON speaker_interest_form(hackathon_id);
CREATE INDEX idx_mentor_hackathon ON mentor_interest_form(hackathon_id);
CREATE INDEX idx_judge_hackathon ON judge_interest_form(hackathon_id);
```





```sql
-- Cleanup script
DROP TRIGGER IF EXISTS 
  update_hackathons_updated_at,
  update_users_updated_at,
  update_interest_form_updated_at,
  update_registration_form_updated_at,
  update_speaker_form_updated_at,
  update_mentor_form_updated_at,
  update_judge_form_updated_at,
  update_resumes_updated_at;

DROP FUNCTION IF EXISTS update_updated_at_column();

DROP INDEX IF EXISTS 
  idx_users_email,
  idx_users_google_id,
  idx_users_github_id,
  idx_users_approved_confirmed,
  idx_users_created_at,
  idx_hackathons_status_dates,
  idx_interest_user_hackathon,
  idx_registration_user_hackathon,
  idx_speaker_user_hackathon,
  idx_mentor_user_hackathon,
  idx_judge_user_hackathon,
  idx_resumes_user_id,
  idx_interest_hackathon,
  idx_registration_hackathon,
  idx_speaker_hackathon,
  idx_mentor_hackathon,
  idx_judge_hackathon;

DROP TABLE IF EXISTS 
  resumes,
  judge_interest_form,
  mentor_interest_form,
  speaker_interest_form,
  hackathon_registration_form,
  hackathon_interest_form,
  users,
  hackathons
  CASCADE;

DROP TYPE IF EXISTS USER_ROLE, HACKATHON_STATUS;
```
``````

