SS SOHEL STUDIO — QR VERIFIED CERTIFICATE SYSTEM
================================================

FILES
- index.html  : Admin login, certificate generator, QR creation and PNG download.
- verify.html : Public verification page opened by scanning the QR code.
- firestore.rules : Database security rules.

IMPORTANT
This is a real online verification setup. It needs a Firebase project and a website URL.
The QR code opens:
https://YOUR-GITHUB-USERNAME.github.io/YOUR-REPOSITORY/verify.html?id=CERTIFICATE_ID

SETUP (one-time)
1. Open https://console.firebase.google.com/ and create a Firebase project.
2. Add a Web App to the project. Copy its Firebase config.
3. In Firebase Console > Authentication > Sign-in method, enable Email/Password.
4. In Authentication > Users, add your studio admin email and password.
5. Open that user and copy its UID.
6. In Firestore Database, create a database (production mode).
7. Publish firestore.rules. Replace ADMIN_UID_HERE with the admin UID.
8. In BOTH index.html and verify.html, replace the firebaseConfig placeholder values with the same real config.
9. In index.html, replace PASTE_ADMIN_UID with the admin UID.
10. Upload index.html and verify.html to one GitHub repository.
11. Enable GitHub Pages: Repository > Settings > Pages > Deploy from branch > main > /(root).
12. Open the published index.html URL, log in as admin, and generate a certificate.

SECURITY
- Do not share the admin password or UID.
- Do not put passwords or private service-account keys in HTML.
- Public read is required so QR scans can verify certificate details.
- Only the configured admin UID can write certificate records.
- The QR is a link to the hosted verification page, not just text embedded in the QR.

NOTES
- Internet is required for Firebase, the QR library, and the hosted verification page.
- The optional photographer photo is printed on the certificate image but is not uploaded to Firebase.
- If you change hosting domain or folder path later, generate new certificates from the new URL.
