# Speak Buddy — v1 (installable app)

English speaking practice: AI tutor + AI-to-AI discussion + casual talk, with big character avatars, subtitles and corrections.

## ၁။ အင်တာနက်ပေါ် တင်မယ် (GitHub Pages — အခမဲ့)
1. github.com မှာ repository အသစ်တစ်ခု ဖွင့်ပါ (ဥပမာ `speakbuddy`၊ Public)။
2. ဒီ folder ထဲက ဖိုင်အားလုံး (`index.html`, `manifest.webmanifest`, `sw.js`, `icons/` folder) ကို repository ထဲ Upload လုပ်ပါ။
3. **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main` / `(root)` → Save။
4. ၁-၂ မိနစ်ကြာရင် `https://သင့်username.github.io/speakbuddy/` လိပ်စာ ရပါမယ်။

API key တွေက ဖိုင်ထဲမှာ မပါပါဘူး။ ဖုန်းထဲက Settings မှာ ကိုယ်တိုင်ထည့်ရမယ်၊ အဲဒီစက်ရဲ့ browser ထဲမှာပဲ သိမ်းတယ်။

## ၂။ ဖုန်းမှာ app အဖြစ် ထည့်မယ်
1. ဖုန်း Chrome နဲ့ အပေါ်က လိပ်စာကို ဖွင့်ပါ။
2. **Settings** tab မှာ API key ထည့်ပါ။ 🎤 ကို ပထမဆုံးနှိပ်ရင် Microphone **Allow** လုပ်ပါ။
3. **Settings** ထဲက **📲 App အဖြစ် ထည့်သွင်းမယ်** ခလုတ်ကို နှိပ်ပါ (မပေါ်ရင် Chrome ရဲ့ ⋮ menu → *Install app* / *Add to Home screen*)။
4. Home screen မှာ Speak Buddy icon ပေါ်ပါမယ်။ ဖွင့်ရင် browser bar မပါဘဲ app အပြည့် ပေါ်ပြီး အင်တာနက်မရှိရင်လည်း မျက်နှာပြင် ဖွင့်လို့ရတယ် (AI နဲ့ ပြောဖို့တော့ အင်တာနက်လိုတယ်)။

## ၃။ APK ဖိုင် လိုရင်
1. အပေါ် ၁ အဆင့်က လိပ်စာကို https://www.pwabuilder.com မှာ ထည့်ပါ။
2. **Package for stores → Android** ကို ရွေးပြီး Download လုပ်ပါ (ဖုန်းထဲ တိုက်ရိုက်သွင်းသုံးဖို့ APK ပါတယ်)။
3. APK ထဲမှာ Chrome engine ကိုပဲ သုံးတာမို့ 🎤 ကလည်း Chrome မှာလိုပဲ အလုပ်လုပ်ပါတယ်။
4. အပေါ်ဘက်မှာ လိပ်စာဘားပါးပါးလေး ပေါ်နေနိုင်ပါတယ်။ ဖယ်ချင်ရင် PWABuilder ပေးတဲ့ `assetlinks.json` ကို သင့် domain ရဲ့ `/.well-known/` မှာ တင်ရပါမယ် (`username.github.io` repository သို့မဟုတ် ကိုယ်ပိုင် domain လိုပါတယ်)။

## မှတ်ချက်
- Update လုပ်ချင်ရင် GitHub မှာ `index.html` ကို အသစ်နဲ့ အစားထိုးပါ။ နောက်တစ်ခါ ဖွင့်ရင် အလိုအလျောက် ပြောင်းပါတယ်။
- `sw.js` ထဲက `CACHE = 'speak-buddy-v5'` ကို v2, v3 စသဖြင့် ပြောင်းရင် cache အဟောင်း ရှင်းပေးတယ်။

## v6 — Login / Signup + အသက်အုပ်စု (Age level)
- ပထမဆုံး ဖွင့်ရင် **Sign up / Log in** စာမျက်နှာ ပေါ်မယ်။ Sign up လုပ်ပြီးရင် **Kids (၅–၁၀) / Teens (၁၁–၁၇) / Adults (၁၈+)** ရွေးရတယ်။
- အုပ်စုအလိုက် **Lessons**, **Roleplay** အခြေအနေတွေ ကွဲပြီး AI tutor ရဲ့ စကားပြောပုံစံ (စကားလုံးလွယ်/ခက်) လည်း ကိုက်အောင် ပြောင်းတယ်။ Profile › Age level မှာ ပြန်ပြောင်းလို့ရ။
- XP, Gems, Streak, Lesson progress, သိမ်းထားတဲ့ စကားလုံးတွေကို account တစ်ခုချင်းစီ သီးသန့် သိမ်းတယ်။
- **မှတ်ချက်:** Account တွေကို ဒီဖုန်း/browser ထဲမှာပဲ သိမ်းတယ် (server မရှိ၊ စက်တစ်ခုနဲ့တစ်ခု sync မလုပ်၊ စကားဝှက်မေ့ရင် ပြန်ယူမရ)။ စကားဝှက်ကို PBKDF2 နဲ့ hash လုပ်သိမ်းတယ်။ စက်ပေါင်းစုံ sync လိုရင် Firebase / Supabase လို backend ချိတ်ရမယ်။
- လက်ရှိ ဒီစက်မှာ ရှိပြီးသား progress ကို ပထမဆုံး Sign up လုပ်တဲ့ account ဆီ အလိုအလျောက် ကူးထည့်ပေးတယ်။
