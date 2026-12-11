# MKSGT site

- The whole site is `index.html`, with no build step. Topics, students, colors and background icons are in the `TOPICS` list near the bottom; the icon SVGs are inlined in `ICONS` (Phosphor Icons, MIT). The INTERLINK (left) and school (right) logos sit in the letterhead band at the top as inline WebP data URIs.
- GitHub Pages serves `main` at https://norve10.github.io/MKSGT/.
- The owner asked for changes to go live directly: commit and push to `main`, no pull request.
- Each student has a video introduction (piece 0, 15 s to 90 s, stored in the public `intros` bucket; uploads need a one-use ticket from `student_upload_ticket`) and up to five titled essays (pieces 1-5); essays, teacher notes, reader comments and votes live in the Supabase project `mksgt` (ref guejjawrdxkwprdubbco). The page only calls its RPC functions (`get_feed`, `student_save`, `teacher_overview`, ...) with the publishable key; the tables have RLS on and no direct access. Student and teacher codes are stored only as bcrypt hashes.
