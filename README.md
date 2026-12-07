YADURIX — APK banane ki guide (Hinglish)
Is project me Flutter + Firebase app ka code hai. Computer par kuch install kiye bina GitHub se APK ban jata hai (free). Neeche ke steps order me karein.
Step 1 — Firebase project
https://console.firebase.google.com -> Add project (naam: yadurix).
Build -> Authentication -> Get started -> Email/Password ko Enable karein.
Build -> Firestore Database -> Create database (production mode). Phir Rules tab me firestore.rules ka poora text paste karke Publish.
Build -> Storage -> Get started. Phir Rules tab me storage.rules ka poora text paste karke Publish. (Storage ke liye Firebase billing plan maang sakta hai — Blaze plan me free quota milta hai.)
Project settings (gear) -> Your apps -> Android icon par click karein.
Android package name: com.yadurix.yadurix   (bilkul yahi likhein)
Register app -> google-services.json download karein. Baaki steps skip karein.
Step 2 — GitHub par code
https://github.com par free account banayein -> New repository (naam: yadurix, Private).
Is zip ke andar ki saari files repo me upload karein (lib, pubspec.yaml, firestore.rules, storage.rules, README.md aur .github folder). Dhyan rahe: .github/workflows/build-apk.yml file apne path par honi chahiye.
Repo ki branch ka naam main rakhein.
Step 3 — Secret me Firebase file
Repo -> Settings -> Secrets and variables -> Actions -> New repository secret.
Name: GOOGLE_SERVICES_JSON
Value: Step 1 me download ki hui google-services.json ko khol kar poora text paste karein. Save.
Step 4 — APK banana
Repo -> Actions tab -> Build YADURIX APK -> Run workflow.
8-12 minute ruken. Green tick aane par run kholein.
Neeche Artifacts -> yadurix-apk download karein, zip kholein, andar app-release.apk hai.
APK ko phone me bhej kar install karein (Settings me "Install unknown apps" allow karna padega).
Agar build fail ho to run ka error text copy karke mujhe bhej dein.
Step 5 — Pehla admin
App kholein -> नया account बनाएँ -> apna account banayein.
Firebase console -> Authentication -> Users -> apne email ke saamne wala User UID copy karein.
Firestore Database -> Start collection -> Collection ID: admins -> Document ID: wahi UID -> Field: ok (boolean) = true -> Save.
App band karke dobara kholein. Ab Admin panel dikhega.
Step 6 — Payment QR
Admin panel -> Payment tab -> apna QR upload karein (aur chahein to UPI ID). QR badalne par users ke phone me naya QR apne-aap aa jata hai.
Roz ka kaam
Requests tab: user ka UTR dekh kar payment check karein -> ✔ dabayein -> level aur duration chunein.
Users tab: level badalna ya access band karna.
Photos tab: photo upload karein aur uska minimum level chunein.
Dhyan dein
Payment aap haath se verify karte hain (UTR apne bank/UPI app me match karein).
Release APK debug key se sign hota hai; Play Store ke liye alag signing key chahiye hogi.
