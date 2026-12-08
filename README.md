# My Clinic — clinic management web app

An original, browser-only clinic app: patients, visits (SOAP + vitals + prescriptions), queue and appointments, billing in IQD, staff roles, an activity log, Arabic/English (right-to-left) and offline use.
It also has:
- **Gemini AI**, which fills the case from dictation and discusses the case with you.
- **Voice commands** in English and Iraqi Arabic.
- **Storage on this device**, optionally **synced to Google Drive** and encrypted.

There is no server, no build step and no dependencies. It is plain HTML, CSS and JavaScript modules.

---

## 1. Run it

The app must be opened over `https://` or `http://localhost`, because browsers only allow encryption, Google sign-in and the microphone there.

**On your computer (for trying it out):**
```bash
cd clinic-app
python3 -m http.server 8080
```
Then open http://localhost:8080 in **Chrome or Edge**. Those two give the best Arabic voice recognition.

**For the clinic (free hosting), GitHub Pages:**
1. Create a GitHub repository and upload the contents of this folder.
2. Repository → Settings → Pages → Deploy from branch `main` / root.
3. Open `https://<your-user>.github.io/<repo>/`. On a phone or tablet, use "Install app" / "Add to Home Screen".

Netlify or Cloudflare Pages work the same way: drag and drop the folder.

## 2. First run
1. Enter the clinic name and create the **Administrator** account.
2. Go to **Users & roles** and add staff:

| Role | Can do |
|---|---|
| Administrator | Everything, including settings, API keys, users and erasing data |
| Doctor | Patients, visits, prescriptions, finalize/reopen visits, AI, Drive sync, read billing |
| Nurse | Patients, vital signs, attachments, appointments (cannot write notes or prescriptions) |
| Receptionist | Patients (demographics), appointments/queue, invoices. **No clinical notes** |
| Accountant | Invoices, revenue, the patient list |

To change what a role can do, go to **Users & roles → Roles & permissions** and tick or untick permissions. You can also rename roles or add your own (e.g. *Lab technician*, *Pharmacist*). The Administrator always keeps every permission, and a role cannot be deleted while users still have it.

## 2b. Customize (sidebar → 🎨 Customize, administrators)
- **Case sheet:**
  - Tick the sections your visits show, reorder them with ▲▼, rename them, set the box height, and add your own sections (ECG, Echo, Spirometry, Diabetic foot…).
  - "Start from specialty" loads a preset: Internal medicine, General practice, Cardiology, Pediatrics, Ob/Gyn, Surgery or Dentistry. You also pick the specialty and its sections **at sign-up**.
  - In any visit, **Show hidden sections** reveals the rest. A hidden section that already holds data is always shown, so nothing disappears.
  - The AI fills exactly the sections that are shown, including your custom ones.
  - Voice/typed commands work for any section by name, e.g. "Spirometry: FEV1 78%".
- **Prescription design:**
  - Paper size (A5, A4, Letter, Half-letter), English and Arabic header, logo, qualifications, accent colour, font size, margins, bilingual labels, footer note, and which blocks print (diagnosis, allergies, vitals, advice, follow-up, signature).
  - A live preview updates as you type, and **Print test page** checks the alignment.
  - On **pre-printed letterhead paper**, untick "Print the header" and set the blank space at the top and bottom in millimetres.
- **Handwritten pages:**
  - In a visit (✍ section) or on the patient page, write with a finger, stylus (pressure-sensitive; "Stylus only" ignores your palm) or mouse.
  - Tools: lined, plain or grid paper, 4 colours, eraser and undo.
  - Pages are saved as images in the patient's attachments, synced to Drive, and can be reopened to continue writing.
  - **✨ AI read** sends the page to Gemini and fills the case sheet from your handwriting. You review it first, as with dictation.

## 2c. iPad (with or without Apple Pencil) and Android phone
- **Install it as an app:**
  - iPad: in **Safari**, open the app → Share → *Add to Home Screen*.
  - Android: in **Chrome** → ⋮ → *Install app*.
- **Apple Pencil:** the first time the Pencil touches a handwritten page, *Pencil only* switches on. From then on your palm and fingers scroll instead of drawing, and the app remembers this on that iPad. Untick it to write with your finger.
- **Phone:**
  - Visits show a bottom bar: Save · Dictate · AI fill · Write · Discuss · Rx.
  - Handwritten pages open at 160 % zoom, with − / ＋ buttons. One finger writes; two fingers scroll.
- **Voice on iPad:**
  - Safari's speech recognition stops after each phrase, so the app restarts it until you press Stop. If "Arabic (Iraq)" is unavailable, it falls back to Arabic (Saudi) and then generic Arabic.
  - If the browser has no speech recognition, the app tells you to use the **🎤 key on the on-screen keyboard**, which works in every text box.
  - If the microphone is refused, check iPad Settings → Safari → Microphone, and Settings → Privacy → Speech Recognition.
- Text boxes use 16 px text so Safari does not zoom in each time you tap one.

## 3. Gemini AI (Settings → Gemini AI)
1. Create a key at https://aistudio.google.com/apikey and paste it in Settings. The key is kept **only in that browser** and is never synced.
2. Press **Load available models** and pick one. The default is `gemini-2.5-flash`; check the list for newer models.
3. In a visit, the **AI assistant** panel has two tabs:
   - **Dictate & fill:** speak or type the case (Arabic, English or mixed), then press **Fill case with AI**. You get a preview with a tick box for each field. Applied text is highlighted yellow until you edit it. The AI also lists **missing information** and **red flags**.
   - **Discuss case:** a chat that sees the current case record. It is instructed to prefer ESC, then ACC/AHA, NICE and WHO, to consider local availability in Iraq, and to state uncertainty. It can read replies aloud, and you can ask by voice.

**Privacy.** By default the AI receives only the patient's age and sex plus the clinical data. Name and phone are not sent unless you tick the option. Google's free Gemini tier may use prompts to improve its products, so **use a billing-enabled key for real patient data**. Check Google's current Gemini API terms.

## 4. Voice commands
Press 🎤 in the top bar (or **Alt+M**), or type in the same box. Common commands work **offline, without AI**:

| English | Arabic |
|---|---|
| open patients / appointments / billing / settings | افتح المرضى / المواعيد / الحسابات |
| search Ahmed | ابحث عن أحمد |
| new patient · new visit · new appointment | مريض جديد · زيارة جديدة · موعد جديد |
| BP 140 over 90 · pulse 88 · temperature 38.2 · weight 85 · sugar 160 · oxygen 95 | الضغط 140 على 90 · النبض 88 · الحرارة · الوزن · السكر |
| diagnosis …  · plan … · complaint … | التشخيص … · الخطة … |
| dictate · fill the case · print prescription · save · sync | إملاء · املأ الحالة · اطبع الوصفة · احفظ · زامن |

With a Gemini key you can also speak freely, for example "book Ali tomorrow at 10 for follow-up" or "add amlodipine 5 mg once daily". Gemini then picks the action.
The voice language is chosen in Settings. Chrome sends recognition audio to Google's speech service.

## 5. Google Drive (Settings → Google Drive)
Data is always saved on the device (IndexedDB). With Drive connected, it is **also** saved to the folder **"My Clinic App Data"** in your Drive: `clinic-data.json` plus your attachment files. Saving happens automatically about 15 seconds after changes and every 5 minutes.

One-time setup to get a Client ID:
1. https://console.cloud.google.com → create a project.
2. *APIs & Services → Library* → enable **Google Drive API**.
3. *OAuth consent screen* → External → add your Gmail (and staff accounts) as **test users**.
4. *Credentials → Create credentials → OAuth client ID → Web application*. Under **Authorized JavaScript origins**, add the app's address (e.g. `https://you.github.io` and `http://localhost:8080`).
5. Paste the Client ID in Settings and press **Connect Google Drive**.

- **Passphrase:** set a backup passphrase so the Drive copy is AES-256 encrypted. Every device needs the same passphrase, and it is never stored on Drive.
- **Several devices** (reception PC + doctor laptop): connect each to the same Google account and passphrase. The app merges records, and the newer edit wins.
- **Scope:** `drive.file`, so the app can only see files it created. It cannot read the rest of your Drive.
- **Local backup:** Settings → Export backup file (e.g. weekly to a USB stick). Import merges the data back.

## 6. Safety and limits (please read)
- **AI output is a draft.** The clinician reviews every field; the app highlights AI-filled text and never saves it without you pressing Apply.
- **Roles are enforced in the app on each device.** Someone with full access to a device could still read the browser's storage. Use OS user accounts and screen locks, and for internet-facing multi-user access add a server (see Next steps).
- **Clinical calculators** (BMI, eGFR CKD-EPI 2021, BP flags) are aids only.
- Patient data in Google Drive and Gemini is subject to Google's terms. Decide with your institution what is acceptable, and get patient consent where required.

## 7. Files
```
index.html            app page (strict Content-Security-Policy)
styles.css            light/dark, right-to-left, print styles for prescriptions
sw.js                 offline cache
js/app.js             login, layout, router, command bar, sync status
js/auth.js            users, roles, permissions, PBKDF2 password hashes, audit
js/db.js              IndexedDB storage
js/gemini.js          Gemini: fill case (JSON schema), discuss case, command understanding (function calling)
js/voice.js           speech recognition and speech output
js/commands.js        local English/Arabic command parser and command actions
js/drive.js           Google sign-in and Drive REST
js/sync.js            backup, AES-GCM encryption, merge, Drive sync
js/clinical.js        BMI, eGFR, BP flags
js/casesheet.js       case-sheet sections and specialty presets
js/rxprint.js         prescription design and printing
js/handwriting.js     handwritten pages (canvas)
js/i18n.js            Arabic translations
js/views/*.js         dashboard, patients, visit, appointments, billing, admin (users/roles, settings, log), customize
```

## 8. Next steps (ideas)
- A real backend (e.g. Supabase or Firebase with row-level security) for true multi-user access from anywhere.
- Lab-result trends, a drug-interaction check, WhatsApp appointment reminders, PDF reports, and a print layout for sick leave.
- Sending dictation audio straight to Gemini for better mixed Arabic/English medical transcription.
