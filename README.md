# Lost & Found App

An Android app that helps users report lost or found items so they can be reunited with their owners. Built for SIT305 — Pass Task 7.1.

## Features

- Create a new advert (Lost or Found) with name, phone, description, date, location, category, and optional image
- View all items in a single list, sorted newest first
- **Filter** items by category (Electronics, Pets, Wallets, Other)
- **Upload an image** from the device gallery for each post
- **Relative timestamp** ("2 days ago") on every listing
- View full details of any item
- Remove a listing once the owner is found

## Tech Stack

- **Language:** Java
- **Platform:** Android (minSdk 24+)
- **Database:** SQLite (via `SQLiteOpenHelper`)
- **UI:** XML layouts, `RecyclerView`, `Spinner`, `AlertDialog`
- **Image Picker:** Android Storage Access Framework (`ActivityResultContracts.OpenDocument`) with persistable URI permissions

## Project Structure

```
app/src/main/java/com/adityasuhag/lostandfound/
├── MainActivity.java         // Entry screen with two buttons
├── AddAdvertActivity.java    // Form to create new listings
├── AllItemsActivity.java     // List of all items with category filter
├── ItemDetailActivity.java   // Detail view with Remove button
├── ItemAdapter.java          // RecyclerView adapter for list rows
├── LostFoundItem.java        // POJO model class
└── DatabaseHelper.java       // SQLite schema and CRUD operations

app/src/main/res/layout/
├── activity_main.xml
├── activity_add_advert.xml
├── activity_all_items.xml
├── activity_item_detail.xml
└── item_row.xml
```

## How to Run

1. Clone this repository
2. Open the project in Android Studio (Hedgehog or newer recommended)
3. Sync Gradle
4. Run on an emulator or physical device (API 24+)

## Subtask Implementations

| Subtask | Implementation |
|---|---|
| Category filter | `Spinner` in `AllItemsActivity` calls `DatabaseHelper.getItemsByCategory(category)` |
| Image upload | `ActivityResultContracts.OpenDocument` in `AddAdvertActivity` with persistable URI permission |
| Date/time stamp | `System.currentTimeMillis()` saved on insert; displayed via `DateUtils.getRelativeTimeSpanString` |

## AI / LLM Use

Portions of this project were developed with assistance from Claude (Anthropic). See the LLM Declaration in the submission document for full details.

## Author

Aditya Suhag — Deakin University, SIT305
