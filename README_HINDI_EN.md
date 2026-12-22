# Sony AI — Native Android Source Code (Kotlin + Jetpack Compose)

> **Developer / निर्माता:** परशुराम कुमार (Parshuram Kumar)
> **DOB:** 13 फरवरी 2009 · **Education:** मैट्रिक पास
> **Address:** ग्राम चैनपुर, पोस्ट जोठा, थाना रजौन, जिला बांका, बिहार, भारत (पिन कोड: 813109)

> **Important Note / महत्वपूर्ण सूचना:**
> इस वेब एनवायरनमेंट में Android SDK / Gradle / Java उपलब्ध नहीं है, इसलिए यहाँ से सीधे compiled `.apk` फाइल जनरेट नहीं की जा सकती।
> नीचे दिया गया प्रोजेक्ट **100% असली Native Android (Kotlin + Jetpack Compose, Android 11+ / API 30–35)** सोर्स कोड है, जिसे आप **2 मिनट में GitHub Actions** या **Android Studio** से `.apk` में बदल सकते हैं।

---

## Option 1: Free Cloud APK Build (No PC / Android Studio Needed)
1. इस ZIP को extract करें।
2. GitHub पर एक नया **Private Repository** बनाएं और ये सभी फाइलें upload/push करें।
3. Repository के **Actions** टैब में जाएं और **Build Sony AI APK** workflow को run करें।
4. ~3 मिनट में build पूरा हो जाएगा — **Artifacts** से `SonyAI-debug.apk` डाउनलोड करें।
5. अपने Android फ़ोन पर **Install unknown apps** की अनुमति देकर install करें।

## Option 2: Build with Android Studio (PC / Mac)
1. ZIP extract करें और **Android Studio (Ladybug या नया)** में `SonyAI-Android` folder खोलें।
2. प्रोजेक्ट root में `local.properties` फाइल में जोड़ें (या Backend Proxy URL सेट करें — recommended):
   ```properties
   SONY_API_PROXY_URL=https://ais-dev-foy4bwc4akz5lcbcxo7m35-530786077298.asia-southeast1.run.app
   ```
   *(API Key को APK में हार्डकोड न करें — हमेशा अपने server proxy `/api/chat` का उपयोग करें।)*
3. Gradle Sync पूरा होने दें।
4. ऊपर मेन्यू में **Build > Build Bundle(s) / APK(s) > Build APK(s)** पर क्लिक करें।
5. तैयार APK आपको `app/build/outputs/apk/debug/app-debug.apk` पर मिलेगा।

## Permissions Included (Android 11+)
- `RECORD_AUDIO` — Hindi voice input & "Hi Sony" wake word
- `CAMERA` & `FLASHLIGHT` — Camera launch & rear LED torch control
- `POST_NOTIFICATIONS` & `SCHEDULE_EXACT_ALARM` — Reliable background reminders & alarms
- `FOREGROUND_SERVICE` & `FOREGROUND_SERVICE_MICROPHONE` — Wake-word listening where Android permits
- `CALL_PHONE` — Papa / contact calling (ALWAYS asks Sir for confirmation first)
- `READ_CONTACTS` — Contact lookup
- `RECEIVE_BOOT_COMPLETED` — Restores alarms after phone restart

## Optimized for 4GB RAM Android Phones
- Lightweight Compose UI without heavy third-party image loaders
- Low-memory R8 minification & resource shrinking enabled for release builds
- Coroutine Dispatchers.IO for network and local storage tasks
- Proper lifecycle cleanup for SpeechRecognizer and TextToSpeech
prk parshu. ram. kumar
