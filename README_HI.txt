THE ART SALOON - नया अपडेट

इस पैक में:
1. नया mobile-friendly salon design
2. Customer booking request form (Owner approval के बाद ही confirm)
3. Approve करने पर ग्राहक के नंबर पर WhatsApp chat और pre-filled confirmation खुलता है; WhatsApp में Send दबाना होगा। यह automatic API message नहीं है।
4. Staff को केवल आज का अपना काम दिखता है। अगले दिन पुरानी entries delete नहीं होतीं; आज की screen अपने-आप नई तारीख का काम दिखाती है।
5. Owner किसी भी तारीख का पुराना हिसाब देख सकता है और staff चुनकर entry भी कर सकता है।
6. PWA manifest, service worker और icons शामिल हैं।

जरूरी:
- ZIP के अंदर THE_ART_SALOON_UPGRADE folder की files को GitHub repository के root में upload/replace करें।
- Firestore Rules में firestore.rules का पूरा content paste करके Publish करें।
- Firebase में पुराना data delete नहीं होगा। पुराने records जिनमें workDate नहीं है, उनका दिन createdAt से निकाला जाता है।
- Customer booking requests के लिए bookings collection अपने-आप पहली request पर बनेगा।
- Staff/Owner login IDs और passwords पहले जैसे ही रहेंगे।
- यह अभी web/PWA app है, APK नहीं।
