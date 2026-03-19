# Master-Detail Flow App

An Android contacts app demonstrating the Master-Detail pattern — a RecyclerView list of contacts (master) and a detailed view for each selected contact (detail), with data passed using Parcelable.

---

## Output Screenshots

<p align="center">
  <img src="https://github.com/user-attachments/assets/59278c74-c867-497d-835a-e6d4c6227cdf" width="22%"/>
  <img src="https://github.com/user-attachments/assets/255d1874-5453-49f4-a17a-cc350a9c649e" width="22%"/>
  <img src="https://github.com/user-attachments/assets/2ec46347-c033-417e-b674-6c2bd5f613e7" width="22%"/>
  <img src="https://github.com/user-attachments/assets/4265a7cb-a1fb-4964-8c74-2d483e57edb2" width="22%"/>
</p>

## Features

- RecyclerView master list with 8 contacts (name, phone, company)
- Tap a contact → navigates to `DetailActivity` via Intent
- `Contact` data class implements `Parcelable` for safe data passing
- Detail screen shows: 📞 Phone, ✉️ Email, 🏢 Company, 📍 Address
- Toolbar back navigation with `onSupportNavigateUp()`
- Purple Material Components theme (`#6200EE`)

---

## Project Structure

```
src/main/java/com/project/mod3cs2/
├── MainActivity.kt              ← Contact list + RecyclerView setup
├── utils/DetailActivity.kt      ← Contact detail display
├── adapter/ContactAdapter.kt    ← RecyclerView adapter
├── model/Contact.kt             ← Parcelable data model
└── utils/ContactDataGenerator.kt← 8 hardcoded contacts

res/layout/
├── activity_main.xml            ← Toolbar + RecyclerView
├── activity_detail.xml          ← Toolbar + scrollable detail fields
└── item_contact.xml             ← CardView with name, phone, company
```

---

## How Data Passes Between Activities

```kotlin
// Master → Detail
val intent = Intent(this, DetailActivity::class.java)
intent.putExtra("contact", contact)   // Parcelable
startActivity(intent)

// In DetailActivity
val contact = intent.getParcelableExtra("contact", Contact::class.java)
```

---

## Requirements

- Android Studio Hedgehog or later
- Min SDK: 24
- Language: Kotlin
- Theme: Material Components Purple (`#6200EE`)
