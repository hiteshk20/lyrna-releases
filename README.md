<p align="center">
  <img src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg7cDhFXEoYaPADXKoHeVGbj66-Jh6ezNFa8QM6mJ7uIKa77CLM8wAS_Kl_7d2De_2vBgQ62qwBzM32TEjZ2Qu_SuA6Rg1HCmpoc96RbSDSpAFuDre-sRIBKYzM0FUd56Vr42JQV17JwRnirBLHo2qioFKfyLC7_TVAD7W_QTBUjAPrRXe01M5i3tetn_H8/s1600/lyrna_header_img.png" alt="Lyrna — Private. Offline. Built for Real Cycles." width="780" />
</p>

<h1 align="center">Lyrna — Private. Offline. Built for Real Cycles.</h1>

<p align="center">
  <strong>A quiet, 100% offline Android sanctuary for menstrual cycle, BBT, and symptom tracking.</strong><br />
  Zero cloud servers · Zero accounts · Zero ads · Zero <code>INTERNET</code> permission
</p>

<p align="center">
  <a href="https://github.com/hiteshk20/lyrna-releases/releases/latest/download/lyrna-android.apk"><strong>⬇ Download Latest Android APK</strong></a>
  &nbsp;·&nbsp;
  <a href="https://lyrnacare.blogspot.com/">Official Website</a>
  &nbsp;·&nbsp;
  <a href="https://lyrnacare.blogspot.com/p/privacy-policy.html">Privacy Policy</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/hiteshk20/lyrna-releases/releases">All Releases &amp; Checksums</a>
</p>

---

## Why Lyrna Exists (For Women, Without the Anxiety)

Most period trackers treat a human body like a 28-day clock — and treat your intimate health history like an advertising asset.

If your cycle shifts by three days because of stress, travel, or PCOS, typical apps flash red **"LATE!"** alerts that trigger unnecessary panic. When you just want to log cramps during a migraine, you are hit with bright neon screens, pop-up ads, login walls, or paywalls hiding your own history.

**Lyrna was designed from the ground up around emotional safety and real biology:**

* **Arrival Windows, Not Red Alarms:** Instead of a stressful single countdown date, Lyrna frames your next bleed as a realistic arrival window (e.g., *Dec 15 – Dec 23*) with a calm center estimate.
* **Built for Irregular & PCOS Rhythms:** Had one unusually long or short cycle due to illness or stress? Exclude it as an outlier from your baseline averages with one tap — while keeping the full record intact for your doctor.
* **Gentle on Migraine & PMS Days:** Warm alabaster, botanical sage, and muted terracotta tones replace harsh white glare and visual clutter.
* **Discreet in Shared Spaces:** With local PIN/biometric lock and Android's `FLAG_SECURE` screen-blanking in Recent Apps, you never have to worry when family or friends borrow your phone.
* **Walk Into Doctor Visits Prepared:** Stop trying to remember six months of dates in a 5-minute clinic appointment. Generate a clean, offline **Doctor Visit Summary PDF** (3M, 6M, 12M, All History, or Month-Wise) right on your phone.

---

## Built Like a Vault (For Developers & Privacy Audits)

Privacy shouldn't be a marketing promise — it should be an **architectural guarantee** you can verify yourself in Android Settings.

| Guarantee | How Lyrna Enforces It |
| :--- | :--- |
| **Physically Offline** | Omits `android.permission.INTERNET` and `com.google.android.gms.permission.AD_ID` from the Android manifest. The OS itself blocks any network call. |
| **Local-Only Storage** | All cycle logs, BBT entries (°C / °F), symptoms, and notes stay strictly in on-device SQLite storage. Zero backend servers, zero analytics SDKs. |
| **Zero Identity Required** | No email, phone number, or cloud login. Open the app and start logging privately in seconds. |
| **Portable Encrypted Backups** | Switching phones? Export a passphrase-encrypted `.lyrna` backup file locally and restore it offline on your new device. |
| **One-Tap Permanent Wipe** | Erase your entire local database anytime via **Settings → Wipe All Local Data** (protected by explicit `WIPE` confirmation). |
| **Verifiable Signed Binaries** | Every APK published here is signed with the developer's release key and ships with a public `SHA256SUMS.txt` fingerprint. |

> **Why is this repository releases-only?**  
> This public repository distributes official signed Android builds, changelogs, and SHA-256 verification files cleanly without requiring an app store account. You can independently verify Lyrna's zero-network behavior on any Android device under **Settings → Apps → Lyrna → Permissions**.

---

## Download & Safe Installation (Android 8.0+)

1. Tap **[Download Latest Android APK](https://github.com/hiteshk20/lyrna-releases/releases/latest/download/lyrna-android.apk)** (or open the [Releases](../../releases) page).
2. *(Optional)* Verify the downloaded file's SHA-256 hash against `SHA256SUMS.txt` attached to the release.
3. Open `lyrna-android.apk` on your Android device. If prompted, allow **Install unknown apps** for your browser or Files app, then tap **Install**.
4. Open **Android Settings → Apps → Lyrna → Permissions** to confirm zero internet or tracking permissions are requested.

*(Note: If you ever switch between this direct APK and a future store build, export a `.lyrna` encrypted backup inside the app first, install the new build, and restore your backup offline.)*

---

## A Note from the Builder

Hi, I'm **Hitesh**, an independent Android developer in India.

I built Lyrna solo because I believe a woman's most personal health rhythm should never be monetized, sold to data brokers, or locked behind subscriptions. Every single feature in Lyrna is 100% free and open to everyone from day one.

If Lyrna brings a little calm to your month and you'd like to encourage an independent builder, you can send a voluntary tip on [Ko-fi](https://ko-fi.com/lyrna). Tips are purely personal gestures of encouragement and are never required for any feature inside the app.

---

## Contact & Grievance Redressal

* **Website:** https://lyrnacare.blogspot.com/
* **Email (Feedback, Bugs & DPDP Act 2023 Grievance):** `official.anantum@gmail.com`  
  *(Please never attach personal health logs or `.lyrna` backup files to support emails.)*

> **Mandatory Medical & Fertility Notice:** Lyrna is an informational wellness and cycle-logging companion. It is not a medical device, does not provide medical advice, diagnosis, or treatment, and must **never** be used as birth control or contraception. Always consult a qualified healthcare professional for medical concerns.
<p align="center">
  <img src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg7cDhFXEoYaPADXKoHeVGbj66-Jh6ezNFa8QM6mJ7uIKa77CLM8wAS_Kl_7d2De_2vBgQ62qwBzM32TEjZ2Qu_SuA6Rg1HCmpoc96RbSDSpAFuDre-sRIBKYzM0FUd56Vr42JQV17JwRnirBLHo2qioFKfyLC7_TVAD7W_QTBUjAPrRXe01M5i3tetn_H8/s1600/lyrna_header_img.png" alt="Lyrna Offline Period Tracker Banner" width="760" />
</p>


### SHA-256 Verification (`lyrna-android.apk`)
`C9603AB947D0E646145C686B7C368DFB0BD4FEAB992A48A240261926EF2B26D7

## App Screenshots

> **Tip:** Swipe left or right on the gallery below (tap any screen to view full size).

<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/9057dc58-5a84-4672-8166-b8612d22cdd7" width="230" alt="Lyrna Today Sanctuary" /><br />
      <sub><strong>1. Today Sanctuary</strong></sub>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/d106247b-9193-4b7f-a168-9e6b335160fc" width="230" alt="Lyrna Adaptive Calendar" /><br />
      <sub><strong>2. Cycle Calendar</strong></sub>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/26ab9b2e-748d-464e-b623-5f892643e54c" width="230" alt="Lyrna Cycle & BBT Insights" /><br />
      <sub><strong>3. BBT &amp; Insights</strong></sub>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/577a9c3f-a1ea-4eca-8992-e030a75abd81" width="230" alt="Lyrna Symptom Patterns" /><br />
      <sub><strong>4. Deep Insights</strong></sub>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/039b501b-2e07-412c-8c67-5c0fd270f895" width="230" alt="Lyrna Offline Vault & Settings" /><br />
      <sub><strong>5. Privacy &amp; Vault</strong></sub>
    </td>
  </tr>
</table>
`
