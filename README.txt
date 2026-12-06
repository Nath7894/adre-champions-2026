ADRE CHAMPIONS 2026 — Connected website build
Supabase project: yhbqykgxsbygxvdgjqct (Mumbai)
Backend schema deployed; championship-api Edge Function deployed.

Open index.html locally for preview. For public launch, deploy this folder to a static host (Netlify, Vercel, or Cloudflare Pages) with index.html at the site root. The static site is configured to call the Supabase project above.

ADMIN SETUP
1. In Supabase Dashboard > Authentication > Users, create/ invite the admin user priyunath000@gmail.com and set a private password.
2. The first successful admin sign-in through this site automatically registers that authenticated user as an admin (email must match exactly).
3. Admin dashboard > paste exactly 70 question objects as JSON and upload. Each object: {"section":"GK","question_en":"Question text","question_as":"optional Assamese","options":["A","B","C","D"],"correct_option":0,"explanation":"optional"}. correct_option is zero-based (0=A,1=B,2=C,3=D).
4. Admin manually checks UPI/bank statement before approving a UTR. Never approve based on UTR entry alone.

PAYMENT QR: supplied QR poster image in assets/payment-qr-poster.webp. Entry fee configured ₹10.

SECURITY NOTES
- Frontend contains only the Supabase publishable key. No service-role/secret key is included.
- Candidate access token is stored locally on the device after registration; do not clear browser data until finished.
- Scores/answer keys are calculated server-side and not sent to candidates.
- Screenshot prevention is not technically guaranteed in browsers.
- Before public launch, verify your Supabase Auth email settings, add the public site URL to Auth redirect/site URL settings, run Security Advisor, and test with separate candidate/admin accounts.
