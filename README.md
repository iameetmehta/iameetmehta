<a href="https://iameetmehta.github.io"><picture><source media="(max-width: 600px)" srcset="assets/hero-mobile.svg"><img src="assets/hero.svg" width="100%" alt="Amit Kumar, Senior Flutter and Android Developer in Delhi, India. 300K+ downloads, 14 apps, 40% fewer crashes, 5 countries."></picture></a>

<p align="center">
  <a href="https://iameetmehta.github.io"><img src="https://img.shields.io/badge/Portfolio-43D9F5?style=for-the-badge" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/iameetmehta"><img src="https://img.shields.io/badge/LinkedIn-0D49B8?style=for-the-badge" alt="LinkedIn"/></a>
  <a href="mailto:iameetmehta@gmail.com"><img src="https://img.shields.io/badge/Email-0B234B?style=for-the-badge" alt="Email"/></a>
</p>

I'm Amit Kumar, a Flutter and Android (Kotlin) developer in Delhi, India. I build eKYC, payment and real-time calling apps for Android and iOS, from the first screen to the store release. Nearly 5 years, 14 apps delivered.

**Open to full-time Flutter or Android roles**, remote or Delhi NCR. Freelance work is welcome too.

## Apps I have built

<a href="https://play.google.com/store/apps/details?id=com.starstell"><picture><source media="(max-width: 600px)" srcset="assets/starstell-mobile.svg"><img src="assets/starstell.svg" width="100%" alt="StarsTell, astrology user and astrologer apps with voice calls, chat and wallet. 300K+ downloads."></picture></a>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.neotel"><img src="assets/neotel.svg" width="410" alt="My Neotel, telecom self-care app for Nauru"/></a>
  <img src="assets/bottomstreet.svg" width="410" alt="BottomStreet, stock market app, team contribution"/>
  <img src="assets/ekyc.svg" width="410" alt="eKYC apps for telecom operators in Mauritius and Solomon Islands"/>
  <a href="https://play.google.com/store/apps/details?id=com.maangal_maangal.maangal"><img src="assets/maangal.svg" width="410" alt="Maangal, matrimonial app, team contribution"/></a>
</p>

On Google Play: [StarsTell user app](https://play.google.com/store/apps/details?id=com.starstell), [StarsTell astrologer app](https://play.google.com/store/apps/details?id=com.astrologer.starstell), [My Neotel](https://play.google.com/store/apps/details?id=com.neotel), [Maangal](https://play.google.com/store/apps/details?id=com.maangal_maangal.maangal)

<details>
<summary><b>How a live call works in StarsTell</b></summary>

```mermaid
sequenceDiagram
    participant U as User App
    participant S as Server
    participant Z as ZegoCloud
    participant A as Astrologer App
    U->>S: Request call (check balance)
    S->>A: FCM push, incoming call banner
    A->>Z: Join room
    U->>Z: Join room
    Z-->>U: Audio stream connected
    Note over U,A: Wall-clock billing timer starts
    A->>Z: Custom command: CALL_END_MANUAL
    Z-->>U: Hang-up signal
    U->>S: Update call status, open review screen
```
</details>

<details>
<summary><b>More apps</b></summary>

- **LookOver**: quality inspection app for factories. Works without internet, stores data and marked-up photos in Sqflite, and syncs later.
- **BMobile Selfcare**: balance, top-ups and plans for prepaid customers in Solomon Islands, paid with Stripe.
- **Agri-Reach**: AgriTech app.
</details>

## Skills

<img src="https://skillicons.dev/icons?i=flutter,dart,kotlin,androidstudio,firebase,git,figma,postman&perline=8" alt="Flutter, Dart, Kotlin, Android Studio, Firebase, Git, Figma, Postman"/>

| Area | Tools |
|:--|:--|
| **Flutter** | Flutter, Dart, Riverpod, BLoC / Cubit, Provider, GetX, Platform Channels |
| **Android** | Kotlin, Jetpack Compose, Coroutines, Flow, Hilt, Room, WorkManager, Retrofit |
| **Calls and chat** | ZegoCloud, Ably, Agora, Pusher, WebSockets, FCM |
| **Payments** | Razorpay, Stripe, PayPal, wallets, in-app purchases |
| **Architecture** | Clean Architecture, MVVM, offline-first, unit, widget and integration tests |
| **Release and quality** | Play Store, App Store, CI/CD, Crashlytics, Sentry, Mixpanel, CleverTap |

## Experience

<picture><source media="(max-width: 600px)" srcset="assets/experience-mobile.svg"><img src="assets/experience.svg" width="100%" alt="Experience timeline from 2021 to 2026. The same details are in the text version below."></picture>

<details>
<summary><b>Experience as text</b></summary>

| When | Role | What I did |
|:--|:--|:--|
| **Aug 2023 to Oct 2026** | Senior Mobile App Developer<br/>Astrology & Telecom Company | Only mobile developer in a 3-person tech team. Two astrology apps, plus 8 telecom apps across 4 countries. |
| **Jan 2023 to Aug 2023** | Mobile App Developer<br/>Handicraft ERP Company | Offline quality inspection app, CI/CD for Play Store releases, mentored 3 juniors. |
| **Dec 2021 to Jan 2023** | Mobile Application Developer<br/>School ERP Company | Native Android with Kotlin, Jetpack Compose and MVVM. Stripe, PayPal, Spotify and Apple Music integrations. |
</details>

## Contact

<a href="mailto:iameetmehta@gmail.com"><picture><source media="(max-width: 600px)" srcset="assets/contact-mobile.svg"><img src="assets/contact.svg" width="100%" alt="Need a mobile developer who ships? Email iameetmehta@gmail.com"></picture></a>

Email [iameetmehta@gmail.com](mailto:iameetmehta@gmail.com) or message me on [LinkedIn](https://www.linkedin.com/in/iameetmehta).
