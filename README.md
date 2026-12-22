# Class10 Notes Website
GitHub Pages par daalne ke liye:
1. GitHub par naya repository banao, naam: class10-notes
2. Is folder ki saari file repository mein upload karo
3. Repository Settings > Pages > Branch: main, Folder: / (root) > Save
4. Kuch minute mein website live ho jayegi: https://USERNAME.github.io/class10-notes/
PDF jodne ke liye pdfs folder mein PDF daalo aur pdfs.json mein uska naam, subject aur file path likho.

## Chhota update bina app install (2026-12-22)
- Website/PDF ka chhota change sirf website push se app mein refresh hokar aa jayega. Iske liye APK update popup NAHI bhejna hai.
- Har website change par index.html mein SITE_VERSION aur site-version.txt dono mein ek hi naya version likho. App/website 45 second, app wapas khulne, aur online hone par check karke khud refresh karega. PDF khula ho ya upload pending ho to refresh ruk kar baad mein hoga.
- PDF list hamesha no-store fetch hoti hai. Purana local PDF cache 5 minute se purana ho to screen par nahi dikhta.
- Sirf bada native change (Android code, permission, icon, menu/fullscreen jaisa app ke andar ka kaam) ho tabhi APK version badha kar Drive APK + manifest replace karo aur install update popup bhejo.
