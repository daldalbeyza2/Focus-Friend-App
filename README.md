# Focus Friend — Lofi Pomodoro and Room Decoration Application

**Focus Friend** is an Android application developed with Java and the Android SDK that combines a Pomodoro focus timer with room decoration elements to gamify study habits and support sustained concentration.

## Features

* **Pomodoro Focus Timer (`StudyTimer`)**
  * Preset duration options (15, 25, 45, and 60 minutes) and custom duration input.
  * Coin reward system granting 10 coins per 60 seconds of active focus and a 20-coin completion bonus.
  * Thread-safe countdown execution on the main thread using `Handler` and `Looper.getMainLooper()`.

* **Shop and Room Decoration (`RoomItem` and `LofiAnimationOverlayView`)**
  * Item catalog organized into Plants, Decor, and Cat categories with purchase, placement, and removal functionality.
  * Custom `View` (`Canvas`) rendering featuring ambient lamp lighting, floating dust particles, and animated room decorations.

* **Monthly Calendar and Planner**
  * Daily task entry and editing with monthly progress tracking (`Progress X/31`).
  * Persistent input fields for daily focus priorities and monthly goals.

* **Study Computer (`WebView` and Notes)**
  * Integrated `WebView` access to curated YouTube Lofi playlists and Google.
  * Local note creation and listing, alongside quick-review flashcards (`StudyAlbumItem`).

* **Persistent Data Management (`SharedPreferences`)**
  * Local storage of coin balance, cumulative study duration, unlocked and placed items, notes, and calendar tasks across application sessions.

## Object-Oriented Programming (OOP) Architecture

The project applies core Java OOP principles within a practical Android development context:

| Principle | Implementation |
| :--- | :--- |
| **Encapsulation** | Instance fields in `Player`, `RoomItem`, `Note`, `WeeklyPlan`, and `StudyAlbumItem` are declared `private`. State modifications such as spending coins and placing items are controlled via `spendCoins()`, `unlockItem()`, and `setItemPlaced()`. |
| **Inheritance** | `MainActivity` extends Android's `AppCompatActivity` class, and `LofiAnimationOverlayView` extends the `View` superclass. |
| **Polymorphism** | Lifecycle and callback methods (`onCreate()`, `onDraw()`, `run()`, `onTick()`, `onFinish()`) are specialized via `@Override`. Constructors in `LofiAnimationOverlayView` are overloaded with multiple parameter signatures. |
| **Abstraction / Interface** | The `TimerCallback` interface defined inside `StudyTimer` decouples timer execution logic from the user interface (`MainActivity`) through an abstract communication contract. |

## Project Structure

* `MainActivity.java` — Coordinates screen management, dialogs, shop logic, calendar, study computer, and data flow.
* `Player.java` — Manages coin balance, cumulative study time (`long`), item ownership/placement, and `SharedPreferences` persistence.
* `StudyTimer.java` — Implements the `Handler`-based countdown, `TimerCallback` interface, and time formatting (`formatTime`).
* `LofiAnimationOverlayView.java` — Handles custom `Canvas` rendering, lighting and particle effects, and item animations.
* `RoomItem.java` — Data model for shop items (`iconResId`, category, price).
* `Note.java`, `StudyAlbumItem.java`, `WeeklyPlan.java` — Data models for notes, study flashcards, and planning.

## Technologies Used

* **Language:** Java
* **Platform:** Android Studio, Android SDK
* **Storage:** `SharedPreferences` (XML)
* **UI and Graphics:** XML Layouts, Custom `View` (`Canvas`), `WebView`

## License

This project is licensed under the MIT License.