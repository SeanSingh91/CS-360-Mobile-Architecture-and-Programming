# CS-360-Mobile-Architecture-and-Programming

## Repository contents

| File | What it is |
|---|---|
| `GursharanSingh_Option1_InventoryApp.zip` | The complete Android Studio project from Project Three (Java, XML layouts, SQLite). It contains the finalized UI that started as my Project Two design. |
| `GursharanSingh_Option1_InventoryApp_LaunchPlan.docx` | *(Optional)* The launch plan covering the store listing, supported Android versions, permissions and monetization. |

**To run it:** unzip the archive, open the `StockItUp` folder (the one with `settings.gradle.kts`) in Android Studio, let Gradle sync, and run it on an emulator or a device with Android 7.0 (API 24) or newer.

---

## Reflection

### What were the app's requirements and goals, and what user need did it address?

Stock It Up is a small inventory tracker for warehouses and stockrooms. In most of the small operations I looked at, counts are written on a clipboard and copied into a spreadsheet at the end of the day, so the "official" number is always a few hours old. The app tries to fix that one problem: when someone pulls a box off a shelf, the count changes right then, and when a shelf runs out, somebody hears about it right then.

The project had five required pieces: a SQLite database with a users table and an items table, a login screen that can also create an account, a grid showing every item and its quantity, the ability to add, delete and adjust items, and an SMS alert when stock runs out. I designed for three kinds of users who share one app: a floor associate updating counts mid-shift, often wearing gloves; a manager who wants to see trouble at a glance; and a small business owner who wants something free that works offline on one phone without any IT setup.

### What screens and features did the users need, and how did the UI keep them in mind?

The app is built around one rule: **the inventory grid is home base, and nothing is more than two taps away from it.** The research I did on Sortly and inFlow early in the course showed that workers stop using a tool once it starts costing them extra taps, so I treated every extra screen as something that had to justify itself.

The final app has these screens:

- **Login and sign-up.** Errors appear directly under the field they belong to, and the buttons stay disabled until the input is valid, so users fix mistakes before submitting instead of after.
- **Inventory grid** (a `RecyclerView`). Each row has the item name, a large quantity and +/− buttons. A summary line at the top shows how many items are tracked and how many are out of stock. Items at zero get a red edge and an "Out of stock" label, so a manager can spot them without reading every number.
- **Set quantity dialog.** Tapping the number lets a user type an exact count after a recount, instead of pressing + forty times.
- **Item editor.** Used both to add items and to edit existing ones (name, location note, quantity and a per-item alert level). I added the edit mode after instructor feedback pointed out that there was no way to rename an item. I had missed a need that any real user would hit within a week.
- **Alert settings.** A screen that explains *why* the app wants SMS permission before Android's system prompt appears.

A few smaller choices carried a lot of weight. All tap targets are at least 48dp, which is Google's recommended minimum and matters for someone using a gloved thumb (Google, n.d.-a). Deleting an item shows a Snackbar with **Undo** instead of an "Are you sure?" pop-up, because a confirmation dialog interrupts every delete to guard against the rare mistake, while Undo only costs time when a mistake actually happens. Red is used only to mean "out of stock," so the color never has a second meaning on the screen. I think the design works because it is built around what users do most often, changing a count, and makes that the fastest thing in the app.

### How did I approach coding the app, and how will I use those strategies later?

I built the app in layers and tested each one before starting the next: the UI first in Project Two, then the database, then the features that depend on both, such as alerts and permissions. The most useful strategy was **separating responsibilities with the repository pattern.** The activities never write SQL. `LoginActivity` asks `UserRepository` to log a user in, the grid asks `ItemRepository` to create, read, update or delete an item, and `InventoryDatabase` (a `SQLiteOpenHelper`) is the only class that knows the schema. Because of that separation, the screens could be changed without breaking the data layer, and the data layer could be tested without opening a screen.

Other techniques I relied on:

- **Parameterized queries** (`?` placeholders) for all user input, which prevents SQL injection.
- **Salted, hashed passwords.** `PasswordHasher` uses PBKDF2 with a random salt for each user and compares hashes in constant time, so the database never stores a readable password (OWASP Foundation, n.d.).
- **Database work off the main thread.** A small `DbExecutor` class runs disk I/O and hashing in the background, so the grid keeps scrolling smoothly. The screen updates right away and the database catches up a moment later.
- **An enum for results instead of a boolean.** `UserRepository` returns outcomes like `SUCCESS` or `USERNAME_TAKEN`, so the UI can show the right message under the right field.
- **try-with-resources** around every `Cursor`, so database resources are always closed.

These habits are not specific to Android. Keeping the UI out of data logic, never trusting raw input, and moving slow work off the thread users interact with apply equally to a web backend or a desktop app, and I plan to bring them into my capstone and future work.

### How did I test the code, and what did testing reveal?

Most of my testing was structured manual testing on the Android emulator. I wrote out a checklist of 18 cases covering login failures, duplicate usernames, adding items, invalid quantities, editing, delete with Undo, and alert behavior, and I went through all of them after each major change. The most important case was the **restart test**: change and delete some items, close the app completely, and reopen it. A grid that resets after a restart means the data was only ever in memory, and that is the bug a grader, or a manager, would find first.

I tested SMS twice, once choosing **Allow** and once choosing **Deny**, to confirm the app still works fully when the user declines. Android requires dangerous permissions like `SEND_SMS` to be requested at runtime and recommends asking in context, when the user reaches the feature that needs it (Google, n.d.-b). I also used Logcat to track down crashes, and I cleared the warnings in Android Studio's Problems panel instead of ignoring them.

Testing turned up real problems that the layout preview never showed. In Project Two, my login buttons looked fine in the editor, but tapping them on the emulator showed they weren't responding. Later, testing showed that pressing − on an item already at zero could send the same SMS again and again. I fixed that by only sending an alert when a count *crosses* the item's alert level going down. Testing matters because it is the only way to learn how the app behaves, as opposed to how I meant it to behave.

### Where did I have to innovate to overcome a challenge?

The most interesting challenge came from the minimum Android version. I wanted to hash passwords with PBKDF2 using SHA-256, but that algorithm is only available from API 26, and the app supports API 24. Raising the minimum would have cut off older phones, which a small business is likely to have. Instead, I used PBKDF2 with HMAC-SHA1, which is available on every supported version and is still considered acceptable inside PBKDF2. It was the first time I saw a deployment decision directly limit what code I could write.

The second challenge was making SMS a bonus instead of a requirement. The manifest marks telephony hardware as optional, so the app can install on devices without a phone radio. `SmsNotifier` checks the permission again right before every send, and if no text goes out, the app shows an on-screen Snackbar with a shortcut to the alert settings. On Android 12 and later, the code also avoids the deprecated `SmsManager.getDefault()`. As a result, the app never fails just because a user said no.

### Where was I most successful in demonstrating my skills?

I'm proudest of the **data and alert layer**: the repositories, the password hashing, the background executor, and the low-stock logic that ties them to the UI. It is where the course material on databases, threading, permissions and user-centered design all come together. It is also the part of the project where I can best explain *why* each line exists, not just what it does. For example, rows are found again by their database id instead of their list position, because a pending Undo can shift the list while a dialog is open.

There is also room to improve, and I want to be honest about it. The app uses 20,000 PBKDF2 iterations, which is well below what OWASP currently recommends for SHA-1. A production version should raise that number substantially or move to a memory-hard algorithm such as Argon2id. I would also replace my manual checklist with automated JUnit and Espresso tests, and consider migrating from raw SQLite to Room. Knowing where an artifact falls short is part of what I took away from this course.

---

## References

Google. (n.d.-a). *Make apps more accessible*. Android Developers. https://developer.android.com/guide/topics/ui/accessibility/apps

Google. (n.d.-b). *Request runtime permissions*. Android Developers. https://developer.android.com/training/permissions/requesting

OWASP Foundation. (n.d.). *Password storage cheat sheet*. OWASP Cheat Sheet Series. https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html


