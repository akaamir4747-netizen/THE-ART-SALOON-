THE ART SALOON – Firebase starter package

IMPORTANT
- This is a web app starter/PWA, not a signed Android APK or iOS app.
- It needs to be hosted on HTTPS to use phone OTP reliably.
- Phone provider is already enabled in your Firebase project.
- Firebase web config is public client configuration; never share service-account private keys.

FILES
- index.html: app with Firebase Phone OTP, Firestore records, 50/50 split.
- manifest.webmanifest: installable web app metadata.
- firestore.rules: access rules matching this app.

REQUIRED SETUP
1. Host the files on HTTPS (Firebase Hosting, GitHub Pages, or another static HTTPS host).
2. In Firebase Authentication > Settings > Authorized domains, add the hosting domain if it is not already listed.
3. Open the hosted app and sign in with the owner's phone number using OTP.
4. Copy the UID shown after login.
5. Firebase Console > Firestore Database > Data > Start collection:
   Collection ID: users
   Document ID: paste that UID
   Fields:
     name (string): Aamir AK
     role (string): owner
6. Each staff member must sign in once with their own phone number. Copy their UID and create users/{UID} with:
     name (string): Rijvan / Arman / Riyan / Rehan
     role (string): staff
7. After creating each profile, the user can refresh/reopen the app.

NOTE
- User profile documents must be created by the project owner in Firebase Console; client rules intentionally prevent users assigning themselves the owner role.
- This starter app currently lets each signed-in user add a service record for themselves. Owner sees all records; staff sees only their own.
- Records are stored in Firestore collection "records".
- Commission and shop share are calculated 50% each.
- Firestore rules use the `users` and `records` collections. Publish matching rules before live use.
- Do not publish or deploy code you have not reviewed. Test with your own accounts first.


LOGIN UPDATE (OTP ke bina)
--------------------------
Ab app me Firebase Email/Password login hai. User ko ye Login IDs milengi:
Owner: aamir
Staff: rijvan, arman, riyan, rehan

Firebase Console > Authentication > Sign-in method me Email/Password ko Enable karein.
Authentication > Users > Add user me ye accounts banayein:
aamir@theartsaloon.app
rijvan@theartsaloon.app
arman@theartsaloon.app
riyan@theartsaloon.app
rehan@theartsaloon.app
Har account ka password aap khud set karein aur surakshit rakhein. Password ko app ke code ya GitHub me kabhi na likhein.

Har account ka UID banne ke baad Firestore > users me usi UID ke naam ka document banayein. Fields:
Owner: name = Aamir AK (string), role = owner (string)
Staff: name = Rijvan/Arman/Riyan/Rehan (string), role = staff (string)

Pehle sirf Owner account banakar test karein. Is updated index.html ko GitHub repository me purani index.html ke upar upload/replace karke commit karein.
