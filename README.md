<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=soft&color=0:F5821F,100:C1272D&height=190&section=header&text=Meet%20Mehta&fontSize=55&fontColor=ffffff&fontAlignY=40&animation=twinkling&desc=I%20build%20apps%20that%20talk%20in%20real-time%20%E2%80%94%20calls,%20chat,%20payments&descSize=17&descAlignY=65" />
</div>

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=24&duration=2500&pause=800&color=F5821F&center=true&vCenter=true&width=700&lines=Mobile+App+Developer+%E2%80%94+Flutter+%26+Android;Real-Time+Systems%3A+VoIP+Calls+%C2%B7+Live+Chat;200K%2B+Users+%C2%B7+14%2B+Apps+%C2%B7+Live+in+5+Countries;Sole+Developer+%E2%80%94+Design+to+Deployment" alt="Typing Animation" />
</div>

<br/>

<div align="center">
  <a href="mailto:iameetmehta@gmail.com"><img src="https://img.shields.io/badge/Email_Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
  <a href="https://linkedin.com/in/iameetmehta"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="https://play.google.com/store/apps/details?id=com.starstell"><img src="https://img.shields.io/badge/My_Live_Apps-F5821F?style=for-the-badge&logo=googleplay&logoColor=white"/></a>
  <img src="https://komarev.com/ghpvc/?username=iameetmehta&color=C1272D&style=for-the-badge&label=Visitors"/>
</div>

<br/>

<div align="center">

| 🗓️ **4+ Years** | 📱 **14+ Apps Shipped** | ⬇️ **300K+ Downloads** | 🌍 **Live in 5 Countries** | 🧑‍💻 **Sole Developer** |
|:---:|:---:|:---:|:---:|:---:|

</div>

---

## 👨‍💻 Who Am I

```dart
sealed class Developer {}

class MeetMehta extends Developer {
  final role      = 'Mobile App Developer — Flutter & Android (Kotlin)';
  final superPower = 'Ships complete apps solo: UI → Code → Test → Store Release';

  final realTime  = ['ZegoCloud Express (VoIP)', 'Ably (Live Chat)', 'FCM', 'Pusher'];
  final mobile    = ['Flutter · Dart · Riverpod', 'Kotlin · Jetpack Compose · MVVM'];
  final payments  = ['Razorpay', 'Stripe', 'PayPal'];

  final shippedIn = ['🇮🇳 India', '🇲🇺 Mauritius', '🇸🇧 Solomon Islands', '🇳🇷 Nauru', '🇹🇹 Trinidad & Tobago'];

  bool get availableForWork => true;
}
```

---

## 🚀 Featured Projects — What Problem Each One Solves

### ⭐ StarsTell — Astrology Consultation Platform &nbsp; `200K+ Downloads`
[![Play Store](https://img.shields.io/badge/Play_Store-User_App-F5821F?style=flat-square&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.starstell)
[![Play Store](https://img.shields.io/badge/Play_Store-Astrologer_App-C1272D?style=flat-square&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.astrologer.starstell)

> **Use case:** A user anywhere in India opens the app, sees which astrologers are online, and starts a **live voice call or chat within seconds** — pays per minute from an in-app wallet.

**What I built (solo):** Two full apps (User + Astrologer). Real-time VoIP with ZegoCloud Express — custom call UI, live billing timer, auto-disconnect, reconnection. Live chat on Ably — typing indicators, presence, offline message queue. Razorpay/PayPal wallet. Crash rate cut **40%**, engagement up **25%**.

`Flutter` `Riverpod` `ZegoCloud Express` `Ably` `Razorpay` `Firebase` `Mixpanel` `CleverTap`

<details>
<summary>🔍 <b>Peek inside: Real-time call architecture I designed</b></summary>

```mermaid
sequenceDiagram
    participant U as User App
    participant S as Server
    participant Z as ZegoCloud
    participant A as Astrologer App
    U->>S: Request call (check balance)
    S->>A: FCM push — incoming call banner
    A->>Z: Join room
    U->>Z: Join room
    Z-->>U: Audio stream connected
    Note over U,A: Wall-clock billing timer starts
    A->>Z: Custom command: CALL_END_MANUAL
    Z-->>U: Hang-up signal
    U->>S: Update call status → Review screen
```
</details>

---

### 🛡️ Chili eKYC — Digital SIM Verification (Mauritius) &nbsp; `10K+ Downloads`
[![Play Store](https://img.shields.io/badge/Play_Store-3DDC84?style=flat-square&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.chili.ekyc)
[![App Store](https://img.shields.io/badge/App_Store-000000?style=flat-square&logo=apple&logoColor=white)](https://apps.apple.com/us/app/chili-ekyc/id6480441555)

> **Use case:** A customer buys a new SIM without visiting a store — **scans their ID (OCR auto-fills the form), takes a liveness-checked selfie, signs digitally** — verified in minutes.

`Flutter` `OCR` `Selfie Liveness` `Digital Signature` `REST APIs`

---

### 📡 BMobile Selfcare + eKYC — Telecom Suite (Solomon Islands)
> **Use case:** Prepaid customers check balance, top-up, and activate plans with **Stripe payments** — plus a full eKYC app for new SIM activation. **Designed A-to-Z by me: wireframes → design system → code → store.**

`Flutter` `Stripe` `OCR` `Liveness` `REST APIs` `Firebase`

---

### 🔍 LookOver — Offline-First Quality Inspection &nbsp; `1K+ Downloads`
[![Play Store](https://img.shields.io/badge/Play_Store-3DDC84?style=flat-square&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.diracerp.lookover)
[![App Store](https://img.shields.io/badge/App_Store-000000?style=flat-square&logo=apple&logoColor=white)](https://apps.apple.com/us/app/lookover/id6451142647)

> **Use case:** Factory inspectors work in warehouses with **zero internet** — app stores everything in local Sqflite DB with image annotation, syncs when back online.

`Flutter` `Sqflite` `Offline-First` `Image Edit/Crop`

---

### 💕 Maangal.com — Community Matrimonial &nbsp; `100K+ Downloads` &nbsp;·&nbsp; 🌾 **Agri-Reach** — AgriTech &nbsp;·&nbsp; 📱 **My Neotel** — Telecom (Nauru)

[More on my resume →](https://linkedin.com/in/iameetmehta)

---

## 🛠️ Tech Arsenal

<div align="center">
  <img src="https://skillicons.dev/icons?i=flutter,dart,kotlin,java,androidstudio,firebase,figma,git,github,postman,docker,gradle&perline=12" />
</div>

<br/>

<div align="center">

![ZegoCloud](https://img.shields.io/badge/ZegoCloud_VoIP-1E73BE?style=for-the-badge)
![Ably](https://img.shields.io/badge/Ably_Realtime-FF5416?style=for-the-badge)
![Riverpod](https://img.shields.io/badge/Riverpod-00B4AB?style=for-the-badge)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)
![Clean Architecture](https://img.shields.io/badge/Clean_Architecture-1A1A2E?style=for-the-badge)
![Razorpay](https://img.shields.io/badge/Razorpay-3395FF?style=for-the-badge&logo=razorpay&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=for-the-badge&logo=stripe&logoColor=white)
![MVVM](https://img.shields.io/badge/MVVM-563D7C?style=for-the-badge)

</div>

---

## 💼 Journey

```
2023 ─────────────────────────────────────────▶ Present
 │  🌟 Starstell Astrology — Mobile App Developer
 │     Two live apps · 200K+ users · Real-time calls & chat · Sole developer
 │     └─ Telecom projects via World Phone IT (partner) — 8 apps, 5 countries
 │
2023 (Jan – Aug)
 │  🔧 DiracERP — Mobile App Developer
 │     Offline-first ERP apps · Mentored 3+ juniors · CI/CD
 │
2021 ─ 2023
 │  💡 Mavian Infotech — Flutter & Native Android
 │     Jetpack Compose + Kotlin · Method Channels · Spotify/Apple Music APIs
 ▼
```

---

## 📊 GitHub Activity

<div align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=iameetmehta&theme=radical&no-frame=true&no-bg=true&column=7&margin-w=8" />
</div>

<div align="center">
  <img height="165em" src="https://github-readme-stats.vercel.app/api?username=iameetmehta&show_icons=true&theme=radical&include_all_commits=true&count_private=true&hide_border=true&bg_color=0D1117&title_color=F5821F&icon_color=C1272D" />
  <img height="165em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=iameetmehta&layout=compact&theme=radical&hide_border=true&bg_color=0D1117&title_color=F5821F" />
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com/?user=iameetmehta&theme=radical&hide_border=true&background=0D1117&ring=F5821F&fire=C1272D&currStreakLabel=F5821F" />
</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/iameetmehta/iameetmehta/output/github-contribution-grid-snake-dark.svg" alt="Snake animation" />
</div>

---

<div align="center">

### 💬 Open to Flutter & Android roles · Freelance · Remote

<a href="mailto:iameetmehta@gmail.com"><img src="https://img.shields.io/badge/Let's_Talk-iameetmehta@gmail.com-F5821F?style=for-the-badge&logo=gmail&logoColor=white"/></a>

</div>

<!-- SEO: Flutter Developer Delhi, Mobile App Developer India, Android Kotlin Jetpack Compose Developer, Real-Time VoIP Flutter, ZegoCloud Ably Integration, eKYC Biometric App Developer, Riverpod Clean Architecture, Remote Flutter Developer for Hire -->

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=soft&color=0:C1272D,100:F5821F&height=100&section=footer" />
</div>
