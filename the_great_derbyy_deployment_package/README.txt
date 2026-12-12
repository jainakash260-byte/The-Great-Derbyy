THE GREAT DERBYY — FIRST DEPLOYMENT PACKAGE

Upload the contents of this ZIP into the root of your GitHub repository:
https://github.com/jainakash260-byte/The-Great-Derbyy

In Render create a Web Service from that repository:
Runtime: Node
Build command: npm install
Start command: npm start
Plan: Free (subject to Render limits)

Add these Render environment variables:
SUPABASE_URL = https://msdpjnwuezmjsomsasac.supabase.co
SUPABASE_SERVICE_ROLE_KEY = your Supabase service_role/secret key (NEVER put this in GitHub or browser files)
REFEREE_PIN = choose a private referee PIN
ADMIN_PIN = choose a different private admin PIN

After deployment, use:
https://YOUR-RENDER-SERVICE.onrender.com/referee
https://YOUR-RENDER-SERVICE.onrender.com/admin
https://YOUR-RENDER-SERVICE.onrender.com/display

IMPORTANT:
- Keep the Supabase service role key secret and enter it only in Render environment settings.
- This first build polls scores every 2.5 seconds; it does not yet use Supabase Realtime.
- Passport numbers are checked for format, but participant roster assignments are not yet loaded.
- Approval currently updates the submission, ledger and team score in separate database requests. Before a live event, this should be replaced with an atomic database function and fully tested to prevent partial updates after network failures.
- Test thoroughly with sample data before event day. Free hosting may sleep when idle.
