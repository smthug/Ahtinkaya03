# မြန်မာ ပြက္ခဒိန် — Android App

ဒီ project က မြန်မာ ပြက္ခဒိန်ကို Android app (APK) အဖြစ် build လုပ်ဖို့ပါ။
App က အင်တာနက် မလိုဘဲ အလုပ်လုပ်ပါတယ်။ ထည့်ထားတဲ့ အထူးနေ့တွေကို ဖုန်းထဲမှာ သိမ်းပါတယ်။

## နည်းလမ်း ၁ — GitHub ကနေ အခမဲ့ build လုပ်ခြင်း (ကွန်ပျူတာမှာ ဘာမှ install မလိုပါ)
1. github.com မှာ repository အသစ် တစ်ခု လုပ်ပါ။
2. ဒီ folder ထဲက ဖိုင်အားလုံးကို upload လုပ်ပါ (`.github` folder ပါ ပါရပါမယ်)။
3. **Actions** tab ကို သွားပါ။ "Build APK" က အလိုအလျောက် စ run ပါလိမ့်မယ် (၃–၅ မိနစ်ခန့်)။
4. ပြီးရင် run ကို နှိပ်ပြီး အောက်ခြေ **Artifacts** ထဲက `myanmar-calendar-apk` ကို download လုပ်ပါ။
5. Zip ကို ဖြည်ပြီး `.apk` ဖိုင်ကို ဖုန်းထဲ ထည့်၊ install လုပ်ပါ။
   ("Unknown sources / အမည်မသိ ရင်းမြစ်မှ install" ကို ခွင့်ပြုဖို့ ဖုန်းက မေးနိုင်ပါတယ်။)

## နည်းလမ်း ၂ — Android Studio နဲ့ build လုပ်ခြင်း
1. Android Studio ကို install လုပ်ပါ။
2. **File → Open** နဲ့ ဒီ folder ကို ဖွင့်ပါ။ Gradle sync ပြီးအောင် စောင့်ပါ။
3. **Build → Build App Bundle(s) / APK(s) → Build APK(s)** ကို နှိပ်ပါ။
4. APK က `app/build/outputs/apk/` ထဲမှာ ရပါမယ်။

Command line နဲ့ဆိုရင် (Android SDK ရှိရမယ်) - `./gradlew assembleRelease`

## မှတ်ချက်
- Release APK ကို debug key နဲ့ sign ထားတာမို့ တိုက်ရိုက် install လုပ်လို့ရပါတယ်။ Google Play မှာ တင်ချင်ရင် ကိုယ်ပိုင် keystore နဲ့ ပြန် sign ရပါမယ်။
- ပြက္ခဒိန် စာမျက်နှာက `app/src/main/assets/index.html` ပါ။ ပြင်ချင်ရင် ဒီဖိုင်ကို ပြင်ပြီး ပြန် build လုပ်ပါ။
- App ID: `com.mmcalendar.app`
