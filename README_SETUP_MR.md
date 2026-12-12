# सोनगीर रक्तदान शिबिर — Firebase + GitHub Pages

## ZIP मधील फाइल्स
- `index.html` — रक्तदाता नोंदणी, Admin OTP आणि Dashboard
- `database.rules.json` — Realtime Database सुरक्षा नियम
- `README_SETUP_MR.md` — हा मराठी मार्गदर्शक

## 1. Firebase Web Config भरा
`index.html` उघडा. `firebaseConfig` मध्ये Firebase Console मधील खरे values भरा:
- apiKey
- authDomain
- databaseURL
- projectId
- storageBucket
- messagingSenderId
- appId

`databaseURL` हा Realtime Database च्या Data पेजवर दिसणारा URL वापरा.

## 2. Authentication
Firebase Console > Authentication > Get started > Sign-in method > Phone Enable करा.
SMS region policy मध्ये India (+91) allow करा.
GitHub Pages domain प्रकाशित झाल्यावर Authentication > Settings > Authorized domains मध्ये `USERNAME.github.io` जोडा.

## 3. Realtime Database
Firebase Console > Build > Realtime Database > Create Database.
`database.rules.json` मधील rules Realtime Database > Rules मध्ये paste करून Publish करा.

महत्त्वाचे: Public donor registration साठी database rules मध्ये फक्त नवीन नोंद तयार करण्याची परवानगी आहे. सार्वजनिक वाचन बंद आहे. Admin ला वाचणे/डिलीट करणे शक्य होण्यासाठी Admin UID `/admins/{UID}` येथे `true` म्हणून नोंदवणे आवश्यक आहे. Admin UID जोडण्यासाठी प्रथम Phone Auth ने एकदा sign-in करून Firebase Authentication मधून UID मिळवा; नंतर Console मधील Database Data मध्ये `admins` node manually तयार करा. Rules मुळे Admin स्वतःच्या UID node मध्ये write करू शकत नाही; Console मधूनच करा.

## 4. GitHub Pages
Repository च्या root मध्ये `index.html` upload करा. Settings > Pages > Deploy from a branch > `main` > `/(root)` > Save.

## 5. Admin login
Admin फोन नंबर +91 सह टाका, SMS OTP verify करा. Firebase Authentication मधील त्या user चा UID `/admins/{UID}` मध्ये true असावा. त्यानंतर या demo मध्ये PIN `123456` वापरता येईल.

## SECURITY — Demo PIN
`123456` हा PIN HTML/JavaScript मध्ये client-side demo gate आहे. तो production-grade PIN security नाही; source code पाहणारा कोणीही तो शोधू शकतो. प्रत्यक्ष वापरापूर्वी हा PIN काढून server-side Cloud Functions / trusted backend द्वारे PIN verification लागू करा. Demo PIN ला वास्तविक सुरक्षा समजू नका.

## वैयक्तिक माहिती
मोबाईल नंबर व रक्तदाता माहिती वैयक्तिक माहिती आहे. आयोजकांची स्पष्ट संमती घ्या, गरजेपुरती माहितीच घ्या, आणि अधिकृत Admin UID मर्यादित ठेवा. Firebase SMS quota / शुल्क / धोरणे लागू होऊ शकतात. Service Account private key कधीही HTML किंवा GitHub मध्ये ठेवू नका.

## सध्या काय तयार नाही
हा starter project आहे. Firebase project config, Authentication, Database, Admin UID आणि GitHub Pages तुम्हाला स्वतःच्या खात्यात configure करावे लागतील. Config न भरता Demo page दिसेल, पण Firebase operations चालणार नाहीत.
