# TECH4300 Assessment 01 — AI conversation record

This partial transcript covers the Android employee profile app and its UI/UX presentation. The available messages are translated into Australian English. English passages supplied in the original chats are reproduced as written.

Sections 1–3 retain the earlier presentation exchanges and continuation requests. Section 4 contains the assessment-related conversation from the Android project chat in chronological order, including user-facing progress updates, code examples and source links. Section 5 completes the four earlier questions with recovered replies. Section 6 records the final presentation review and citation follow-up. Section headings and editorial notes were added for navigation. This is a historical record, not a corrected reference list: discrepancies in source dates and citation counts from the original replies have been retained. Visual and interactive elements are represented in text, and transient source citation widgets are not reproduced as interactive links.

## 1. Presentation and evidence bank

### 1.1 Finding references

**Student — original chat prompt**

Let’s move on to the presentation. It needs to follow this format.

**Your presentation must include the following sections:**

1. Introduction
2. What is the difference between UI and UX?
3. What are UI constraints?
4. UI Constraint #1  
   a. What is the UI constraint?  
   b. What would be the impact on the end users if it was not met?  
   c. How did you meet the constraint?
5. UI Constraint #2  
   a. What is the UI constraint?  
   b. What would be the impact on the end users if it was not met?  
   c. How did you meet the constraint?
6. UI Constraint #3Page 5 Kaplan Business School Assessment Outline  
   a. What is the UI constraint?  
   b. What would be the impact on the end users if it was not met?  
   c. How did you meet the constraint?
7. Conclusion

Actually, I don’t need slide ideas right now. Could you find 10 references to use across the sections and recommend a referencing style I can use throughout the presentation? Create a simple Markdown file with ten findings. Make it easy to read and include important academic points and how I can use the sources to support my presentation.

**Assistant — recovered original chat reply**

I created a new conversation in Work mode to conduct the research and prepare the `references.md` file.

The research was directed towards **10 relevant and reliable references**, distributed across the following areas:

| Area | Research focus | Planned references |
|---|---|---:|
| Introduction | Importance of UI and UX | 1 |
| UI vs. UX | Concepts and differences | 2 |
| UI Constraints | Definition and foundations | 1 |
| Constraint #1 | Responsiveness and layout adaptation | 2 |
| Constraint #2 | Visual accessibility and contrast | 2 |
| Constraint #3 | Physical screen constraints and usability | 2 |
| Conclusion | Synthesis of previous evidence | — |

For each reference, I requested the title, authorship, year, original link, main findings, academic observations, limitations and suggestions for using the evidence in the presentation.

**Recommended referencing style: Kaplan Harvard**, maintaining consistency between citations on the slides and the reference list at the end of the presentation.

I prioritised official Android documentation, W3C, international standards and academic publications, distinguishing technical recommendations from scientific evidence.

**Note:** I provisionally considered the three constraints based on the development of your Android app. They still need to be checked against the exact assessment requirements and the final implementation.

The research and creation of the Markdown file were handed off to Work; I do not yet have the final file or the ten verified references in this conversation.

*[The following exchange took place in the continuation.]*

**Continuation request**

Continuing from [Referências para apresentação](https://chatgpt.com/c/6b0e65c0-753c-83ec-8fb3-eaefadb469ce): Research 10 credible references for TECH4300 Android UI/UX presentation, map to requested sections and three likely constraints (responsive layouts, accessibility/contrast, display cutouts or touch targets as appropriate), recommend consistent Kaplan Harvard referencing, create simple readable Markdown file in Portuguese with English source titles, academic caveats and practical usage. Verify links and distinguish assumptions from implemented features.

**Assistant**

I’ll check the app’s code to identify which constraints you can demonstrate in the presentation and verify the links for the ten references.

**Assistant**

The code confirms a two-column landscape layout and explicit handling of display cutouts. Light and dark themes are also implemented, but the contrast ratios still need to be measured.

**Assistant**

I’ve created the [Markdown file with the 10 verified references](referencias-tech4300.md). The file is in Portuguese, keeps the source titles in English and shows how to use each reference across the seven sections of the presentation. It also includes examples of **Kaplan Harvard** citations and tells you where to check the official guide in MyKBS.

The code confirms that the layout adapts in landscape and handles display cutouts. That’s why I chose cutouts as the third constraint. The file identifies the evidence in the project and the tests still to be done, including measuring contrast in the light and dark themes.

### 1.2 Explaining the evidence

**Student**

Now create another Markdown file with an evidence bank using those same references. Use playful, easy-to-understand language so I can understand what the references say and what useful things I can take from them. You don’t need to focus on how to paraphrase or use them. I can look that up later.

**Assistant**

I’ll create a second Markdown file with an everyday example for each source, keeping the numbering from the first file.

**Assistant**

I’ve created the [Android UI and UX evidence bank](banco-de-evidencias-tech4300.md) with the same **ten references**, in the same order as the first file.

Each entry starts with an everyday situation and explains the idea you can take from the source. The doorbell helps explain why the touch target can be larger than the icon. The ID badge with a hole punched through the name shows how a camera cutout can hide important information.

### 1.3 Introducing the app

**Student**

Quick question. Should I put a screenshot of the app I developed in the introduction?

**Assistant**

Yes, it’s worth putting **a screenshot of your app’s main screen in the introduction**. That way, when you talk about layout, contrast and display cutouts, the class will already know which interface you’re analysing.

I’d use a portrait screenshot next to a short sentence: *“I developed an Android app that displays personal details, employment information and emergency contacts.”* Save the portrait and landscape comparison for the section on responsive layout.

## 2. Checking the sources

### 2.1 Replacing reference 8

**Student — original chat prompt**

I gave you the sources. They’re the two Markdown files. Just do one thing: check them against the chats and see whether the references match up. Reference #8 points to the Kaplan website, but I don’t know whether it’s actually relevant.

*[Original assistant reply unavailable.]*

**Student — original chat prompt**

Update the Markdown files and send me the link so I can copy their contents.

**Continuation request**

Continuing from [Fornecimento de fontes](https://chatgpt.com/c/6b0e7a16-25ac-83ec-9249-ad999f8d80ee): Update the two Markdown files provided, evidence-bank.md and structure.md. Remove Kaplan Academic Integrity as a content reference and replace it with Android Developers GridLayout. Reorganise the references and suffixes in alphabetical order, synchronise the numbers and mentions, retain the remaining content and provide links so I can copy the files. Check the documentation date if possible.

**Assistant**

I’ll locate the two files, check the citations and verify the date in the official GridLayout documentation.

**Assistant**

I’ve updated both Markdown files and saved the revised versions in the project folder. Open the links to copy the contents.

- [evidence-bank.md](evidence-bank.md)
- [structure.md](structure.md)

I replaced *Kaplan Academic Integrity* with *GridLayout*. It’s now reference **2 (Android Developers 2026b)** and supports the two-column landscape layout. I checked that the ten references are in the same alphabetical order in both files and that the numbers, slide mentions and `2026a–g` suffixes match. I kept the Kaplan Harvard formatting guidance and the rest of the content.

The official GridLayout documentation gives **9 October 2026 (UTC)** as its last update. [Android Developers](https://developer.android.com/reference/android/widget/GridLayout)

### 2.2 Correcting the third constraint

**Student — original chat prompt**

Can I refer to the cutout as a “camera notch”?

*[Original assistant reply unavailable.]*

**Student — original chat prompt**

Mate, we need to fix the references again. Constraint #3 is about internationalisation.

*[Original assistant reply unavailable.]*

**Student — original chat prompt**

Update the Markdown files, just the sections affected by the change.

**Continuation request**

Continuing from [Fornecimento de fontes](https://chatgpt.com/c/6b0e7a16-25ac-83ec-9249-ad999f8d80ee): Update only the affected sections in the two Markdown files for the TECH4300 project, /mnt/data/evidence-bank.md and /mnt/data/structure.md (use the updated versions if available). Constraint #3 is Internationalisation (i18n), not display cutouts. Replace the edge-to-edge/display cutout sources with the two Android sources on languages and localisation discussed in the chat. Synchronise the numbering, suffixes, distribution and evidence. Keep GridLayout in place of Kaplan and retain the other sections and their content. Include the AI reference only in the final list if needed to match the previous appendix. No images. Don’t claim implementation or testing that hasn’t been verified. Check the dates and URLs and provide links to the two updated files, identifying the changes and limitations.

**Assistant**

I’ll locate the latest versions of the two Markdown files and retrieve the i18n sources from the chat before editing.

**Assistant**

I found both files in the project and confirmed that the code contains text in English, Spanish and French. Both official i18n pages now show an update on 23 October 2026, so I’ll use those dates to recalculate the citation suffixes.

**Assistant**

I’ve updated the latest versions of the two Markdown files available in the project. The /mnt/data path wasn’t available in this environment.

- [structure.md](structure.md) — I corrected Constraint #3 to **Internationalisation (i18n)** and synchronised the distribution, numbering and suffixes of the references. I kept `GridLayout` and included the ChatGPT reference only in the final list.
- [evidence-bank.md](evidence-bank.md) — I replaced the evidence about display cutouts with the two official i18n sources and documented the English, Spanish and French resources I checked in the code.

I verified the links and used the dates displayed on the official pages. Both Android i18n guides give **23 October 2026**, and the W3C contrast page gives **4 October 2026**. [Localize your app (Views)](https://developer.android.com/topic/architecture/views/resources/localization-views) · [Support different languages and cultures](https://developer.android.com/training/basics/supporting-devices/languages) · [W3C Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)

I checked the app by reading the code. The emulator tests were left as proposed tests, and no images were included.

## 3. Concluding the presentation

### 3.1 English example

**Student**

How could I conclude?

**Assistant**

For the last slide, come back to the three constraints and show how each one helps someone look up details in the profile. You could conclude like this in English:

**Conclusion — TECH4300**

> The employee profile illustrates how three UI constraints shape the user experience. The layout uses one column in portrait and two in landscape to organise the same information. The light and dark themes use theme-aware colours to support readability. The app also defines profile labels and date strings in English, Spanish and French so users can read them in a familiar language.
>
> These design choices aim to make important information, such as the emergency contact, easier to find and read. To evaluate that outcome, the next step is to check the layout in both orientations, measure text contrast in both themes and verify the displayed text after switching languages.

### 3.2 Portuguese example, translated for this record

**Student**

How could I conclude? You can give me the example in Portuguese.

**Assistant**

To conclude, come back to the three constraints and link each one to the purpose of the profile screen: making it easier to read and helping people find important information, such as the emergency contact. You could say something like this:

**Conclusion for the presentation**

> In this project, three interface decisions help explain how the UI can influence the user experience. The layout arranges the information in one column in portrait and two in landscape. The light and dark themes use colours that adapt to the theme, and the text resources include versions of the profile in English, Spanish and French.
>
> These choices aim to make the profile easier to read and help people find important information, such as the emergency contact. To assess whether this aim has been achieved, the next steps would be to measure contrast in both themes, check the text in different languages and observe whether someone can easily locate the emergency contact.

## 4. Android employee profile — conversation from this chat

### 4.1 Building the profile screen

**Student**

Mate, I need a base layout in Android XML.

It’s a screen for an app that manages employees. This is the page for viewing a profile. It should show the following information:

- Employee photo
- First name
- Last name
- Date of birth
- Gender
- Date hired
- Contract expiration date (applicable to non-ongoing employees)
- Position in the company
- Position start date
- Manager’s name
- Emergency Contact

The design also needs to take three constraints into account:

1. The design uses the available space intelligently and adapts well when the screen orientation changes.
2. It provides good contrast and styles that make the app easier to use and meet accessibility requirements (you could use guidelines from Google or the W3C here).
3. Support for internationalisation, with a minimum of two languages, although I’d prefer three (English, Spanish and French, for example).

Important notes:

The assessment doesn’t make the functionality clear, such as whether it’s editable. It does, however, say to create an interface that presents the information efficiently. So I don’t want anything too complex, but I do want to prioritise presentation, clarity and UX.

**Assistant — progress update**

I’ll check the project structure and build the XML profile screen, focusing on readability, screen rotation and the three languages.

**Assistant**

Mate, I implemented the **employee profile** screen in the TECH4300 project. It’s read-only, as you suggested. The header shows the full name and an illustrated avatar in the photo space. The remaining fields are organised into three sections: **personal details**, **employment** and **emergency contact**. The profile uses fictional data, and the contract expiry row is hidden when the employee has an ongoing contract.

- **Screen adaptation.** On a phone in portrait, the sections appear in one scrollable column. When the available width reaches 600 dp, the layout switches to two columns. That way, when the device rotates, the screen makes use of the space when there’s enough width.
- **Accessibility.** The text follows the system font size and can span multiple lines. The headings are identified for TalkBack, and the text and background colours follow the light or dark Material theme.
- **Languages.** The labels, position and gender in the example are available in English, Spanish and French. Dates also follow the language configured on the device.

To open the screen in **Design** or **Split** in Android Studio, start with [activity_main.xml](app/src/main/res/layout/activity_main.xml).

I compiled the XML resources and checked the translations and the two layout variants. I couldn’t validate a full run in the emulator because the environment blocked the local socket Gradle uses.

### 4.2 Linting the code

**Student**

Can you run lint on the code?

**Assistant — progress update**

I’ll run Android Lint on the project and see whether it flags problems in the XML, Kotlin or language resources.

**Assistant**

Mate, **the XML, translation and ID checks passed**. The full Android Lint run is still pending because the environment blocked the local socket Gradle uses to start up.

I confirmed that the XML resources compile, that English, Spanish and French have the same translation keys, and that every ID used by `MainActivity` exists in both the compact layout and the two-column layout. I also checked that no ID appears twice within either variant.

To run the **full lint check**, use the Android Studio terminal in the project root:

```bash
./gradlew :app:lintDebug
```

The report is saved to `app/build/reports/lint-results-debug.html`.

### 4.3 Editing the text

**Student**

Why can’t I change the text?

**Assistant**

Mate, it depends on where you’re trying to change the text. There are three cases on this screen:

| What you want to change | Where to change it |
|---|---|
| **A label**, such as “First name” | In [strings.xml](app/src/main/res/values/strings.xml). The layout uses `@string/first` to retrieve that text. If you’re testing in [Spanish](app/src/main/res/values-es/strings.xml) or [French](app/src/main/res/values-fr/strings.xml), change the corresponding translation. |
| **An employee detail**, such as “Camille” | In the `bindExampleProfile()` function in [MainActivity.kt](app/src/main/java/au/edu/kbs/mobiledevelopment/tech4300_ass01/MainActivity.kt). It populates the fields each time the screen opens. |
| **Text that appears only in the Android Studio preview** | In the XML attribute `tools:text`. It provides sample text for the visual editor. |

For example, if you changed `tools:text="Camille"` to `"Victor"` and the emulator still shows Camille, change **`val firstName = "Camille"`** to **`val firstName = "Victor"`** in `MainActivity` and run the app again. This updates both the header and the *First name* field.

If you meant **tapping the text in the app and typing**, the screen uses `TextView` because it was built as a read-only profile.

### 4.4 Implications of removing the Kotlin changes

**Student**

There was no need to add things to the Kotlin code. Can you undo that?
Let me know what the implications would be first.

**Assistant**

Yes, mate. I can remove the Kotlin I added and keep the profile screen in XML. **I haven’t changed anything yet.**

If I just delete the code, the name, dates and other values will appear in the preview but be empty in the app. To avoid that, I can move the example data into resource files and use `android:text` in the layout. That way, you can edit the profile in XML and see the result in both the preview and the emulator.

Here are the implications:

- **Languages and rotation** will still work. Android selects the English, Spanish or French resources and the layout appropriate for the screen width.
- **Dates** will have a format defined in each language’s resources. At the moment, Kotlin formats them automatically according to the device’s region.
- **Contract expiry** becomes a manual decision in the example. To represent an employee with an ongoing contract, set `android:visibility="gone"` on the expiry row.
- **Accessibility** keeps the same text, colours and sizes. The heading designation for TalkBack can go in the XML from Android 9 onwards. On Android 8.1, which the project also supports, that particular designation depends on Kotlin.

For your assessment, I’d leave `MainActivity` as it came with the project and keep the static profile in XML. That meets the objective of **presenting the information** and makes it easier for you to adjust it in Android Studio. Shall I apply it that way?

### 4.5 Restoring the static XML profile

**Student**

Yes, that meets the requirements.

**Assistant — progress update**

I’ll restore `MainActivity` and move the profile data into XML resources. Then I’ll check that the values appear in both layouts and all three languages.

**Assistant**

Done, mate. I restored the original `MainActivity`. The profile now uses the text defined in XML in both the preview and the app. I kept **Victor Florencio**, as you’d entered it.

To change the name, edit `employee_full_name` for the header and `employee_first` and `employee_last` for the individual fields. All three are in [strings.xml](app/src/main/res/values/strings.xml).

The dates are now text defined for each language. To represent an ongoing contract, set `android:visibility="gone"` on the `row_expiry` row in [profile_employment.xml](app/src/main/res/layout/profile_employment.xml).

I compiled the XML resources and verified that all the text is defined in both layouts and all three languages. The check was static, without running the app in the emulator.

### 4.6 Landscape layout

**Student**

Instead of using profile_details(w600dp), implement the variation in activity_main.xml (land).

**Assistant — progress update**

I’ll move the two-column arrangement into `layout-land/activity_main.xml` and check that both orientations still use the same profile sections.

**Assistant**

I implemented the two columns directly in [layout-land/activity_main.xml](app/src/main/res/layout-land/activity_main.xml) and removed the `w600dp` variant. Screen orientation now determines the layout.

- **Portrait:** one column containing personal details, employment and emergency contact.
- **Landscape:** personal details and emergency contact on the left, employment on the right.

Both orientations reuse the same section XML files. I compiled the resources and checked that each section appears once in each orientation. Visual validation in the emulator is still pending.

### 4.7 How GridLayout works

**Student**

How does Android’s grid layout work?

**Assistant**

Mate, Android’s `GridLayout` organises components into **rows and columns**. If you’ve used CSS Grid, the idea is similar. In Android XML, counting starts at `0`: the first column is `0`, the second is `1`.

Using your profile in **landscape** as an example, you can picture this grid:

| Row | Column 0 | Column 1 |
|---|---|---|
| 0 | Personal details | Employment |
| 1 | Emergency contact | ↳ Employment continues |

The XML expressing this arrangement would be:

```xml
<GridLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:columnCount="2"
    android:rowCount="2">

    <include
        layout="@layout/profile_personal"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_row="0"
        android:layout_column="0"
        android:layout_columnWeight="1"
        android:layout_gravity="fill_horizontal|top" />

    <include
        layout="@layout/profile_employment"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_row="0"
        android:layout_rowSpan="2"
        android:layout_column="1"
        android:layout_columnWeight="1"
        android:layout_gravity="fill_horizontal|top" />

    <include
        layout="@layout/profile_emergency"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_row="1"
        android:layout_column="0"
        android:layout_columnWeight="1"
        android:layout_gravity="fill_horizontal|top" />

</GridLayout>
```

Three details help explain how it behaves:

- **`columnCount="2"`** declares two columns. To divide the available width equally, the example uses `layout_width="0dp"` and `layout_columnWeight="1"` on the items in both columns.
- **`layout_rowSpan="2"`** makes the *Employment* section occupy both rows in the right-hand column. For a header to occupy both **columns**, the equivalent would be `layout_columnSpan="2"`.
- **`layout_gravity="fill_horizontal|top"`** makes each section fill the width of its cell and start at the top.

**For your current screen**, the two vertical `LinearLayout` containers inside a horizontal one already represent what you want well: each column stacks its sections independently. I’d use `GridLayout` if, for example, you wanted **First name** and **Last name** side by side and wanted to make sure the two fields in the next row started at the same height, even if one name wrapped onto two lines.

### 4.8 System bars and the camera cutout

**Student**

Give me an example of how to make the layout “skip over” Android’s default navigation bar/island.

**Assistant**

Mate, `MainActivity` in your project already applies this behaviour to the **system bars**. If by “island” you mean the **camera cutout**, you can include that area in the same calculation, which is particularly useful in *landscape*, when the cutout can be on the side.

Inside the listener you already have, it would look like this:

```kotlin
ViewCompat.setOnApplyWindowInsetsListener(findViewById(R.id.main)) { view, insets ->
    val safeArea = insets.getInsets(
        WindowInsetsCompat.Type.systemBars() or
            WindowInsetsCompat.Type.displayCutout()
    )

    view.setPadding(safeArea.left, safeArea.top, safeArea.right, safeArea.bottom)
    insets
}
```

**The only change to your code would be adding `or WindowInsetsCompat.Type.displayCutout()`.** Android reports how much space to reserve at each edge according to the orientation and navigation mode. The `ScrollView` with the `main` ID receives that spacing, and the inner `LinearLayout` continues to use its `24dp` as a visual margin around the profile.

If you meant **just the gesture bar at the bottom**, the `systemBars()` that’s already in the project covers that case.

### 4.9 Camera cutout in landscape

**Student**

I mean the front camera island at the top, but from what I can see, it’s the landscape layout that’s affected.

**Assistant — progress update**

I’ll check how `MainActivity` applies the space for the bars to the landscape layout and adjust the calculation to include the camera cutout.

**Assistant**

Yes, mate. When you rotate the phone, the camera cutout can end up on the left or right side. The screen already reserved space for the system bars, but the calculation needed to include the cutout as well.

I adjusted [MainActivity.kt](app/src/main/java/au/edu/kbs/mobiledevelopment/tech4300_ass01/MainActivity.kt) to use `displayCutout()` as well. That way, the profile receives spacing on whichever side the camera is on, without needing to set a fixed margin in the XML.

Visual validation is still pending. To check it on the device, rotate it to landscape in both directions and see whether the photo and text stay outside the camera area.

### 4.10 Google’s GridLayout documentation

**Student**

Where can I find the grid layout reference in Google’s documentation?

**Assistant — progress update**

I’ll check the official links for `GridLayout` in XML and for the row and column attributes.

**Assistant**

Mate, Google’s official reference is on **Android Developers**. For your XML layout, these are the two relevant pages:

- **To define the grid**, look up `GridLayout`. In the **XML attributes** section, you’ll find `android:columnCount` and `android:rowCount`, which define the number of columns and rows. [GridLayout — Android Developers](https://developer.android.com/reference/android/widget/GridLayout)
- **To position each item within the grid**, look up `GridLayout.LayoutParams`. This is where you’ll find `android:layout_row`, `android:layout_column` and `android:layout_rowSpan`. In the example of your profile in *landscape*, `layout_rowSpan="2"` is the attribute that allows the **Employment** section to occupy two rows. [GridLayout.LayoutParams — Android Developers](https://developer.android.com/reference/android/widget/GridLayout.LayoutParams)

### 4.11 Giving sections a card appearance

**Student**

How do I make the sections look like cards? Guide me step by step. Don’t change the project.

**Assistant**

Mate, I’d start with the **Personal details** section. Since portrait and *landscape* already use the same `profile_personal.xml`, you can test the card appearance in both orientations by changing a single file. The project already has the Material dependency, so you can use `MaterialCardView` directly in the XML.

**1. Open `profile_personal.xml`**

At the moment, the root of this section is a vertical `<LinearLayout>`. The idea is to put a `MaterialCardView` **around** it. The card draws the background, border and corners. The `LinearLayout` continues to organise the heading and fields.

**2. Wrap the `LinearLayout` in the card**

Use this structure as a guide. Where the comment is, keep the `TextView` elements and fields you’ve already created.

```xml
<com.google.android.material.card.MaterialCardView
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_marginTop="16dp"
    app:cardBackgroundColor="?attr/colorSurface"
    app:cardCornerRadius="16dp"
    app:cardElevation="0dp"
    app:strokeColor="?attr/colorOutlineVariant"
    app:strokeWidth="1dp">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="16dp">

        <!-- Keep the personal details heading and fields here. -->

    </LinearLayout>

</com.google.android.material.card.MaterialCardView>
```

Notice the difference between the two `16dp` spaces: the **`layout_marginTop` on the card** separates one section from the previous one. The **`padding` on the `LinearLayout`** moves the text away from the border. The `wrap_content` height lets the card grow when text wraps onto another line.

**3. Adjust the space above the heading**

In your project, the `ProfileText.Section` style already has **`layout_marginTop="24dp"`**. Inside the card, that `24dp` is added to the `16dp` of padding. To test it just on **Personal details**, add this line to the `TextView` with the ID `heading_personal`:

```xml
android:layout_marginTop="0dp"
```

That makes the heading start `16dp` from the top edge, matching the spacing on the left.

**4. Check it in the preview and repeat**

Open the preview of `activity_main.xml` in portrait and *landscape*. Check whether the border is still visible in the dark theme and whether the values wrap within the card when the font is larger. Once you like the result, apply the same structure to `profile_employment.xml` and `profile_emergency.xml`. Once all three sections are in cards, you can remove the top margin directly from `ProfileText.Section` and dispense with the individual heading adjustments.

For this read-only screen, I’d use **a thin border, rounded corners and zero elevation**, as in the example. That visually separates the sections without suggesting that the employee needs to tap them.

### 4.12 Styling the sections manually

**Student**

Could I apply a style manually?

**Assistant**

Yes, mate. You can use the **`LinearLayout` that’s already there** and give it a card appearance with an **XML drawable**. It’s similar to creating a CSS class with `background`, `border`, `border-radius` and `padding`.

**1. Draw the card background**

Create `res/drawable/profile_card_background.xml`:

```xml
<shape xmlns:android="http://schemas.android.com/apk/res/android"
    android:shape="rectangle">

    <solid android:color="?attr/colorSurface" />

    <stroke
        android:width="1dp"
        android:color="?attr/colorOutlineVariant" />

    <corners android:radius="16dp" />
</shape>
```

The `solid` sets the fill, `stroke` draws the border and `corners` rounds the corners. The colours come from the theme and follow light or dark mode.

**2. Create a style to reuse in all three sections**

Inside `<resources>` in your `res/values/profile_styles.xml`, add:

```xml
<style name="ProfileCard">
    <item name="android:background">@drawable/profile_card_background</item>
    <item name="android:padding">16dp</item>
    <item name="android:layout_marginTop">16dp</item>
</style>
```

The `padding` provides space **inside** the card. The `layout_marginTop` creates space **between** cards.

**3. Apply the style to the section**

In `profile_personal.xml`, add `style="@style/ProfileCard"` to the **outermost** `LinearLayout`, which wraps the heading and all the fields:

```xml
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    style="@style/ProfileCard"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical">
```

One detail in your project: the heading uses `ProfileText.Section`, which already adds `24dp` of top margin. To test the first card, put `android:layout_marginTop="0dp"` on the heading’s `TextView`. That makes the space above it `16dp`, the same as the space on the left.

If you like the preview, just apply **the same `style="@style/ProfileCard"` line** to the root of `profile_employment.xml` and `profile_emergency.xml`. Since both orientations reuse those sections, the style appears in portrait and *landscape*.

### 4.13 Using styles alone

**Student**

Why do I have to use a drawable? Can’t I do it just with styles?

**Assistant**

You can, mate. **If you want to distinguish each section with a background colour and spacing, a `style` alone does the job.** In your `profile_styles.xml`, you can do this:

```xml
<style name="ProfileCard">
    <item name="android:background">?attr/colorSurfaceContainer</item>
    <item name="android:padding">16dp</item>
    <item name="android:layout_marginTop">16dp</item>
</style>
```

Then apply `style="@style/ProfileCard"` to the `LinearLayout` that wraps the section. That creates a rectangular block with a theme colour and internal spacing.

The drawable came into the previous example because of the **border and rounded corners**. A `style` groups attributes that the component understands. Since `LinearLayout` doesn’t have its own attributes for corner radius or border thickness, you define that drawing in the `background`. `MaterialCardView` provides `cardCornerRadius`, `strokeWidth` and `strokeColor`, so you can configure all three directly in the style without creating a separate drawable.

For your profile, I’d start with the example above. You can see in the preview whether the difference in background alone separates the sections clearly.

### 4.14 Text and cell height

**Student**

If I put a TextView in a cell, how do I make the height of the text and the cell fit the content?

**Assistant**

Mate, in `GridLayout`, use **`android:layout_height="wrap_content"` on the `TextView`**. That way, if the text wraps onto two lines, its height grows to show both.

For example, to have text occupy the width of one column in your two-column grid:

```xml
<TextView
    android:layout_width="0dp"
    android:layout_height="wrap_content"
    android:layout_row="0"
    android:layout_column="0"
    android:layout_columnWeight="1"
    android:layout_gravity="fill_horizontal|top"
    android:text="@string/employee_full_name" />
```

The **row height** is shared by its cells. If the adjacent cell has three lines of text and the name takes just one, the grid row will have room for three. With `top`, the name stays aligned at the top.

For the whole grid to fit the content, also set `android:layout_height="wrap_content"` on the `GridLayout`. If the cell is a `LinearLayout` that groups **label + value**, use `wrap_content` for the height of that `LinearLayout` and both `TextView` elements.

### 4.15 A heading spanning two columns

**Student**

What if the row has a colspan of 2?

**Assistant**

Yes, mate. If the `GridLayout` has two columns, use **`android:layout_columnSpan="2"`** on the `TextView`. It occupies both columns horizontally, and `wrap_content` continues to adjust the height to the text.

For example, for the **Personal details** heading to occupy the whole first row:

```xml
<TextView
    style="@style/ProfileText.Section"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_row="0"
    android:layout_column="0"
    android:layout_columnSpan="2"
    android:layout_gravity="fill_horizontal"
    android:text="@string/personal" />
```

The `columnSpan="2"` reserves both columns, and `fill_horizontal` makes the `TextView` fill that width. If the heading fits on one line, the height follows that single line of text. If the font is larger and the heading wraps, the row grows.

In your profile, **First name** and **Last name** can go immediately below, both with `layout_row="1"`, one in column `0` and the other in `1`. If the heading appears to have too much space **above** it, check the `layout_marginTop` inherited from `ProfileText.Section`.

### 4.16 Grid gap

**Student**

What about the grid gap?

**Assistant**

Mate, in Android XML’s `GridLayout`, the equivalent of CSS `gap` is to use **margins on the children**. In your case, you can create a **12dp** gap like this:

| Item | Position | Margins |
|---|---|---|
| **Personal details** heading | Row 0, spans 2 columns | `android:layout_marginBottom="12dp"` |
| **First name** | Row 1, column 0 | `android:layout_marginEnd="6dp"` |
| **Last name** | Row 1, column 1 | `android:layout_marginStart="6dp"` |

The `6dp` margins add together in the middle, creating **12dp between the fields**. The outer edges stay aligned with the heading. If each field groups a label and value in a `LinearLayout`, apply the margin to that `LinearLayout`, which is the grid’s direct child.

There’s also `android:useDefaultMargins="true"` on the `GridLayout` to use Android’s default spacing. To choose an exact measurement, such as `12dp`, use explicit margins.

### 4.17 Choosing a cyan

**Student**

Give me the hex code for a nice cyan for the design.

**Assistant**

Mate, for your app I’d use **`#007C91`**. It’s a slightly darker cyan that works well for card headings on a white background.

If you want a supporting colour, **`#E0F7FA`** gives you a very soft cyan background and goes well with a heading in `#007C91`.

### 4.18 Checking the cyan for visual accessibility

**Student**

As long as it doesn’t affect visual accessibility.

**Assistant — progress update**

I’ll check the contrast of the cyan on both backgrounds I suggested.

**Assistant**

Mate, for card headings in the **light theme**, I’d use **`#006B7D`**. It keeps the cyan tone and exceeds the WCAG AA minimum contrast of **4.5:1** for normal-sized text on both backgrounds you’re considering. [W3C — Understanding SC 1.4.3: Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)

| Text colour | White background `#FFFFFF` | Soft cyan background `#E0F7FA` |
|---|---:|---:|
| `#007C91` | 4.89:1 ✅ | 4.39:1 ❌ |
| **`#006B7D`** | **6.18:1 ✅** | **5.55:1 ✅** |

In the **dark theme**, contrast depends on the actual card colour. If you already use `?attr/colorPrimary` for the headings, you can define the cyan in the light theme and keep the dark theme’s own colour.

### 4.19 Changing only the primary colour

**Student**

So how do I change just the primary colour to this cyan?

**Assistant**

Mate, to use **`#006B7D` as the primary colour only in the light theme**, there are two changes to the XML:

**1.** In `res/values/colors.xml`, add this line inside `<resources>`:

```xml
<color name="primary_cyan">#006B7D</color>
```

**2.** In `res/values/themes.xml`, add this line inside the `Base.Theme.TECH4300_ASS01` style:

```xml
<item name="colorPrimary">@color/primary_cyan</item>
```

That’s it. Every heading or component that already uses `?attr/colorPrimary` will use the cyan in the light theme. To preserve the dark theme’s primary colour, leave `res/values-night/themes.xml` as it is.

### 4.20 Google’s guidance on theme attributes and visual accessibility

**Student**

Does Google recommend using the default attribute for visual accessibility?

**Assistant — progress update**

I’ll check what Google’s documentation recommends for theme colours and contrast on Android.

**Assistant**

Yes, mate. Google recommends using **theme attributes** in XML so that colours follow light and dark mode. In the *Themes and styles* section, the documentation specifically mentions `?attr/colorSurface` for the background and `?attr/colorOnSurface` for content on top of it. It also says that you can customise these colours in the theme. [Android Developers — Implement dark theme](https://developer.android.com/develop/ui/views/theming/darktheme#themes_and_styles)

**For your profile**, I’d use `?attr/colorSurface` for the card background, `?attr/colorOnSurface` for employee details and `?attr/colorPrimary` for headings you want to highlight in cyan. That way, the heading gets `#006B7D` in the light theme and the corresponding primary colour in the dark theme.

To justify **visual accessibility**, it helps to distinguish two things: the attribute allows **adaptation to the theme**, and the relationship between the colours actually displayed determines **legibility**. For example, your cyan `#006B7D` on white has a contrast ratio of **6.18:1**, above the **4.5:1** recommended for ordinary text. If the card background changes, check the contrast with the new colour. [Android Developers — Increase text visibility](https://developer.android.com/guide/topics/ui/accessibility/apps#text-visibility)

### 4.21 Zipping the project for submission

**Student**

How do I zip the project for submission? Just guide me and I’ll do it.

**Assistant**

Mate, on a Mac you can do it in **Finder**. If the assessment asks for the **Android Studio project as a ZIP**, I’d do the following:

1. **Save the project** in Android Studio with `⌘S`.
2. In Finder, press `⌘⇧G`, type `~/AndroidStudioProjects` and press **Enter**.
3. **Copy** the `TECH4300_ASS01` folder to the Desktop. Clean up that copy to preserve your working project.
4. Open the copy and press `⌘⇧.` to show hidden files. You can remove `.gradle/`, `.kotlin/`, `.idea/`, the `build/` folders in the root and in `app/`, and the `local.properties` file, if present. That last file stores the SDK path on your Mac.
5. **Check what’s left.** The folder should contain `app/` with its `src/`, the `gradle/` folder, and the files `gradlew`, `gradlew.bat`, `settings.gradle.kts`, `build.gradle.kts` and `gradle.properties`. **Watch the dot:** `gradle/` is part of the project and must go in the ZIP. `.gradle/` is the cache.
6. Go back to the Desktop, right-click the `TECH4300_ASS01` folder and choose **Compress “TECH4300_ASS01”**. Finder creates `TECH4300_ASS01.zip`. If the college requires a particular name, rename the ZIP.

**Before submitting**, copy the ZIP to another folder, extract it and open the extracted copy in Android Studio via **File → Open**. Select the folder containing `settings.gradle.kts`, wait for *Gradle Sync* and run the app. This checks exactly the project the assessor will receive.

### 4.22 Exporting the ZIP through the interface

**Student**

Isn’t there an easier way through the interface?

**Assistant — progress update**

I’ll check the name of the ZIP export option in the Android Studio interface.

**Assistant**

Yes, mate. With the project open in **Android Studio**, click **File → Manage IDE Settings → Export to Zip File…**. [Source cited in the reply — exporting an Android Studio project as a ZIP](https://stackoverflow.com/questions/28030784/how-to-export-an-android-studio-project-as-a-zip-file/64653406)

Choose the **Desktop**, name the file `TECH4300_ASS01.zip` and click **Save**.

If the menu is different in your version, press **⌘⇧A** on the Mac and search for **Export to Zip File**.

### 4.23 Negative impacts of a lack of accessibility

**Student**

Do you have an idea of the negative impacts a lack of accessibility can have?

**Assistant**

Mate, one impact that fits your app is **loss of independence**. Imagine someone with low vision increasing the font size on their phone. If the card has a fixed height and cuts off part of the emergency contact’s phone number, they may need to ask for help to get information they should be able to look up on their own.

You can also use these examples in the presentation:

| Barrier in the interface | Possible impact |
|---|---|
| Poor contrast between the date and the card background | The person may misread a digit and misinterpret the contract end date. |
| The screen reader announces dates without their corresponding labels | It becomes difficult to distinguish the date hired from the position start date. Looking up the information takes longer and becomes more prone to error. |

For the slide, I’d choose **one example** and explain the relationship between the UI decision and the consequence for the person. In English, the first one could read:

*“When text is enlarged, a fixed-height card can cut off an emergency phone number. The user may then need help to retrieve it, delaying contact.”*

## 5. Referencing sources and images on slides

*The previously recorded student prompts are retained below with their recovered assistant replies, translated into Australian English. Visual examples and interactive elements are represented in text; source links are retained where available.*

### 5.1 Harvard reference table

**Student**

Make me a quick table of the 10 Harvard references so I can use them on the slides.

**Assistant**

Mate, here is a quick table with **10 references in Harvard style**, organised according to the sections of the presentation. I have included the short citation you can use directly on the slides.

| # | Harvard reference | In-text citation | Application |
|---|---|---|---|
| 1 | ISO 2019, *Ergonomics of human-system interaction — Part 210: Human-centred design for interactive systems*, [ISO](https://www.iso.org/standard/77520.html). | (ISO 2019) | Introduction |
| 2 | Norman, D & Nielsen, J 1998, *The definition of user experience (UX)*, [Nielsen Norman Group](https://www.nngroup.com/articles/definition-user-experience/). | (Norman & Nielsen 1998) | UI vs. UX |
| 3 | Nielsen, J 1994, *10 usability heuristics for user interface design*, [Nielsen Norman Group](https://www.nngroup.com/articles/ten-usability-heuristics/). | (Nielsen 1994) | UI vs. UX and usability |
| 4 | Norman, D 2013, *The design of everyday things*, revised and expanded edn, Basic Books, New York. [Source](https://jnd.org/books/the-design-of-everyday-things-revised-and-expanded-edition/). | (Norman 2013) | What are UI constraints? |
| 5 | Google n.d.-a, *Responsive/adaptive design with views*, [Android Developers](https://developer.android.com/develop/ui/views/layout/responsive-adaptive-design-with-views). | (Google n.d.-a) | Responsive layouts |
| 6 | Google n.d.-b, *Support different display sizes*, [Android Developers](https://developer.android.com/develop/adaptive-apps/guides/support-different-display-sizes). | (Google n.d.-b) | Portrait and landscape |
| 7 | W3C 2023, *Web Content Accessibility Guidelines (WCAG) 2.2*, [World Wide Web Consortium](https://www.w3.org/TR/2023/REC-WCAG22-20231005/). | (W3C 2023) | Visual accessibility and contrast |
| 8 | Google n.d.-c, *Make apps more accessible (Views)*, [Android Developers](https://developer.android.com/guide/topics/ui/accessibility/views/apps-views). | (Google n.d.-c) | Android accessibility |
| 9 | Google n.d.-d, *Support display cutouts*, [Android Developers](https://developer.android.com/develop/ui/views/layout/display-cutout). | (Google n.d.-d) | Physical screen constraints |
| 10 | Google n.d.-e, *Display content edge-to-edge in views*, [Android Developers](https://developer.android.com/develop/ui/views/layout/edge-to-edge). | (Google n.d.-e) | System bars and window insets |

#### Citation style on slides

I recommend using **Kaplan Harvard**, with the citation immediately after the statement it supports.

**ILLUSTRATIVE EXAMPLE**

**UI Constraint — Visual Accessibility**

**What is the constraint?**

Text must maintain sufficient contrast against its background.

**Impact on end users**

Insufficient contrast can reduce readability, particularly for users with low vision.

(W3C 2023)

#### Important academic observations

- **Norman (2013):** your main theoretical foundation for explaining constraints.
- **ISO (2019):** normative foundation for human-centred design.
- **Nielsen (1994):** foundation for usability principles.
- **W3C (2023):** measurable accessibility criteria, although WCAG was originally designed for the web.
- **Google:** technical foundation for justifying your Android implementation decisions, not experimental scientific evidence.

In the *References* section, organise the references alphabetically, add `viewed 1 December 2026` to the online sources you consult, and adjust the letters `n.d.-a` to `n.d.-e` according to the final alphabetical ordering of titles.

**Note:** I selected these ten sources directly for you because I do not have access to the final outcome of the research handed off to Work. The distribution of the three constraints is also provisional, based on your Android development.

### 5.2 Using images from Google Images

**Student**

What if I paste in an image from Google Images?

**Assistant**

You can, mate. But academically, **you should reference the original source of the image, not Google Images**, because Google is only the search engine.

#### 1. How to cite beneath the image on the slide

*[Visual example: an Android adaptive-layout illustration, representing compact, medium and expanded window sizes.]*

Figure 1: Adaptive layouts (Google n.d.).

Use a small but readable caption immediately below the image.

#### 2. How to reference it on the References slide

The Harvard format for an online image can follow this structure:

**Author Year, *Title of image*, image, Website Name, viewed Day Month Year, URL.**

#### 3. How to reference different types of images

| Image source | Caption on the slide |
|---|---|
| Android documentation | Source: Google (n.d.) |
| Academic article | Source: Author (2024, p. 5) |
| Image you modified | Adapted from Google (n.d.) |
| Screenshot of your app | Source: Author's own work (2026) |
| Diagram created by you | Source: Author's own illustration (2026) |

#### 4. Academic considerations

- Referencing an image does not automatically mean you have permission to use it.
- Prioritise openly licensed images, official documentation or images of your own creation.
- Avoid images without identifiable authorship or origin.
- Include the complete image references with the other references at the end of the presentation.

**For this assessment, I would prioritise screenshots of your own app**, especially in the *How did you meet the constraint?* sections. This way, you can visually demonstrate your implementation, while the academic and technical references support your design decisions.

The format above follows general Harvard conventions; any specific requirements in the Kaplan guide need to be checked.

### 5.3 Referencing the original image source

**Student**

How do I reference the original source on the slide and in the appendix?

**Assistant**

According to the **Kaplan Harvard Referencing** guide, you should place a caption beneath the image, including the figure number, a brief description and the source citation. The complete reference goes in the reference list at the end of the presentation.

#### 1. On the slide (in-text citation)

**UI Constraint — Responsive Design**

*[Illustrative diagram: portrait and landscape screens showing different arrangements of content.]*

Figure 1: Adaptive layouts for different screen sizes (Google n.d.).

*Illustrative example of citation placement.*

#### 2. In the appendix (Reference List)

**Format:**

Author Year, *Title of webpage*, Website Name, viewed Day Month Year, URL.

**Example:**

Google n.d., *Responsive/adaptive design with views*, Android Developers, viewed 1 December 2026, <https://developer.android.com/develop/ui/views/layout/responsive-adaptive-design-with-views>.

#### 3. For different situations

| Situation | Caption below the image |
|---|---|
| Image copied in full | Figure 1: Responsive layouts (Google n.d.). |
| Image modified by you | Figure 2: Responsive layouts (adapted from Google n.d.). |
| Image from a scientific article | Figure 3: User interaction model (Smith 2024, p. 5). |
| Screenshot of your app | Figure 4: Employee profile screen (Author's own work). |

**Important:** if you have already referenced the same page to support an argument in the presentation, you do not need to duplicate the reference in the appendix.

I used the publicly available version 3.2 (2020) of the Kaplan Harvard guide as a basis. I did not confirm whether a newer version exists in MyKBS.

### 5.4 Uxcel image

**Student**

And what about an image with this link? [https://www.google.com/url?sa=t&source=web&rct=j&url=https%3A%2F%2Fuxcel.com%2Fglossary%2Fui-element&ved=0CBcQjRxqFwoTCMDQgtDUsZgDFQAAAAAdAAAAABBa&opi=89978449](https://www.google.com/url?sa=t&source=web&rct=j&url=https%3A%2F%2Fuxcel.com%2Fglossary%2Fui-element&ved=0CBcQjRxqFwoTCMDQgtDUsZgDFQAAAAAdAAAAABBa&opi=89978449)

**Assistant**

I checked the original page. The image belongs to the article *UI Design Element*, by Uxcel. As no individual author or publication date is identifiable, use **Uxcel n.d.**

#### On the slide — below the image

Figure 1: UI design elements (Uxcel n.d.).

#### In the appendix — Reference List (Kaplan Harvard)

Uxcel n.d., *UI design element*, image, Uxcel, viewed 1 December 2026, <https://uxcel.com/glossary/ui-element>.

#### In-text citation — if you also use the article's content

(Uxcel n.d.)

**Academic observation:** Uxcel is an educational platform specialising in UI/UX, but it is not a peer-reviewed scientific publication. It is an appropriate source for illustrating UI concepts, whereas references such as Norman and Nielsen can provide a stronger theoretical foundation.

Do not use that enormous Google link. Always use the original publication's address.

## 6. Final presentation review

### 6.1 Reviewing references, grammar and the appendix

**Student**

Mate, I need a final review. Check whether I used the 10 references. Let me know where reference citations are missing, where there are grammatical errors, and whether the references in the appendix match. Do not change the file; just generate a guide to the adjustments.

*[Attachment: TECH4300 - Slide Presentation.pptx.]*

**Assistant — progress update**

I’ll cross-check the citations on all 12 slides against the appendix, check the sources for each constraint and separate the Australian English corrections by slide. I will not change the PowerPoint.

**Assistant**

Mate, I reviewed all **12 slides of your presentation**, including the tables, screenshots of the app, citations and Appendix A.

The structure follows the seven sections required by the assessment. You also addressed the three mandatory questions for each constraint: definition, impact on users and implementation.

However, I found some referencing and grammar issues that are worth correcting before submission.

**I did not change your file.** Below is the adjustment guide, organised so you can apply it directly in PowerPoint.

#### 1. General diagnosis

| Measure | Result |
|---|---|
| Content references in the appendix | 10, plus one AI reference |
| References with author–date citations | 7/10; some are misplaced |
| Mandatory sections | 7/7 |
| Cited sources missing from the appendix | 1 — Uxcel |

**Highest-priority adjustments**

- **Slide 1:** the subject code is `TECH4200`, but the project is TECH4300. Confirm and correct it.
- **Slide 2:** the ISO standard number is incorrect.
- **Slide 3:** the year of the Norman and Nielsen reference is missing, and Uxcel is not included in the appendix.
- **Slides 7 and 8:** some citations do not correspond to the statements presented.
- **Slides 9 and 10:** internationalisation has no references.
- **Slide 12:** the list still contains sources from the earlier version of the presentation, when we were considering display cutouts as the third constraint.

#### 2. Audit of the 10 references

I used the numbering and suffixes currently in your Appendix A before proposing any changes.

| Current reference | Slide | Assessment |
|---|---|---|
| Android Developers 2026a — Edge-to-edge | — | Not cited |
| Android Developers 2026b — GridLayout | 6 | Correct |
| Android Developers 2026c — Accessibility | 7, 8 | Correct |
| Android Developers 2026d — Responsive/adaptive design | 4, 6 | Correct |
| Android Developers 2026e — Display cutouts | 4 | Partial |
| Android Developers 2026f — Accessibility testing | 8 | Misplaced |
| Android Developers 2026g — Window size classes | 7 | Incorrect |
| ISO 2019 — Human-centred design | 2 | Correct the standard |
| Norman & Nielsen 1998 — UX definition | 3 | Year missing |
| W3C n.d. — Contrast (Minimum) | 4 | Correct |

In addition:

| Additional reference | Issue |
|---|---|
| Uxcel n.d. | Cited in the figure on slide 3, but absent from the appendix. |
| OpenAI 2026 | Present in the appendix, but the entry is incomplete. |
| Android — Internationalisation | Absent from both the slides and the appendix. |

**Detailed count:** eight of the ten sources have identifiable author–date citations, including ISO, whose abbreviation needs to be harmonised with the final list. A ninth source, Norman and Nielsen, is mentioned by name but without the year. Only the edge-to-edge source is completely absent from the content. This does not mean that all existing citations support the correct statements.

#### 3. Grammatical and academic review by slide

The corrections below follow Australian English, preserving your ideas and the presentation's style.

**Slide 1 — Cover**

| Currently | Adjustment |
|---|---|
| TECH4200 | TECH4300 — confirm against the assessment outline |
| Assignment 01 | Assessment 01 |

The second adjustment is optional, to maintain the terminology used by Kaplan.

**Slide 2 — Introduction (high priority)**

| Currently | Correction |
|---|---|
| a user and a taks | a user and a task |
| ISO 9241-201 | ISO 9241-210 |
| present | presents |
| human centric desing | human-centred design |
| which helps us | which help us |
| usage context | the context of use |
| users’ behaviour drive | users’ behaviour drives |

**Reference:** retain ISO 2019.

**Academic observation:** the sentence “We always start with a user and a task” is in quotation marks. If it is a sentence you created to introduce the subject, remove the quotation marks or clarify that it is your own reflection, so that it does not appear to be a direct quotation from the ISO standard.

It would also be useful to briefly identify the app's purpose, because you currently show the screenshot but do not explicitly explain its purpose in the introductory text.

**Slide 3 — UX vs. UI (high priority)**

There is a conceptual issue as well as grammatical errors.

You wrote that the interface encompasses a broad concept. Norman and Nielsen explain that **UX is the broader concept, of which UI is a part**, not the other way around.

| Currently | Suggested correction |
|---|---|
| Norman and Nielsen explain that the interface comprehends a wide concept | Norman and Nielsen (1998) explain that user experience is broader than the user interface. |
| font, collors and icons | fonts, colours and icons |
| how long will take | how long it takes |
| how confident user should feel | how confident users feel |
| an emergency contact in list | an emergency contact in the list |
| may change with priorities | may change the priorities |
| addres | address |

**Academic observation:** time taken to complete a task and user confidence are possible UX indicators, but they do not constitute its complete definition. Your emergency contact example works well to illustrate this difference.

**Image:** the caption is correct in author–date format:

*Figure 1: UI design elements (Uxcel n.d.).*

You only need to add the complete Uxcel reference to the appendix.

**Slide 4 — What are UI constraints?**

| Currently | Correction |
|---|---|
| conditions that the interface must attend | conditions that the interface must satisfy |
| inside a usage context | within a specific context of use |
| Android standardize | Android standardises |
| highest leve | highest level |
| Android also advice | Android also advises |
| device cutout | display cutouts |
| camera island | camera notch |
| WCGA stabilish | WCAG establishes |
| normal size text | normal-sized text |

**Technical and referencing adjustments:**

| Statement | Appropriate source in the current list |
|---|---|
| Window size classes and breakpoints | (Android Developers 2026g) |
| Camera notch | (Android Developers 2026e) |
| Navigation bar and system bars | (Android Developers 2026a) |
| Minimum text contrast | (World Wide Web Consortium n.d.) |

Android's size classification considers the available space in the **app window**, not simply the physical size of the device.

The contrast values presented are correct:

- 4.5:1 for normal text.
- 3:1 for large text.

These values correspond to WCAG success criterion 1.4.3, level AA.

WCAG was developed for web content, but it can be used as a reference for evaluating text contrast in the Android app.

**Slides 5 and 6 — UI Constraint #1**

**Recommended title:** `UI Constraint #1 – Responsive Layout`

*Layout Responsivity* is understandable, but *Responsive Layout* is more natural and consistent with the technical documentation.

| Currently | Correction |
|---|---|
| What counts is the screen size | What matters is the available screen space |
| If not met user can take longer | If the constraint is not met, users may take longer |
| In worst scnarions | In the worst-case scenarios |
| ui can suffer breaks | the layout may break |
| layout xml file | XML layout file |
| the landscape uses a grid layout | the landscape version uses a grid layout |
| both case keep and scrollable view | both orientations use a scrollable layout |

**References:** the responsive/adaptive design and GridLayout citations on slide 6 are appropriate. You do not need to replace them, unless you reorganise the appendix suffixes.

**Positive point:** the portrait and landscape screenshots visually demonstrate the change from one to two columns. This is concrete evidence of your implementation.

Just be careful not to claim that you implemented *window size classes*, because the adaptation presented uses layout variants by orientation. These are related but different approaches.

**Slide 7 — UI Constraint #2 (incorrect reference)**

The reference `(Android Developers 2026g)` corresponds to *Use window size classes*, which does not support text contrast.

Replace it with the reference:

**(World Wide Web Consortium n.d.)**

Preferably, place that reference alongside an objective statement about contrast, not just next to the illustrative sentence about letters fading away.

| Currently | Correction |
|---|---|
| Android also recommend | Android also recommends |
| touchable areas | touch targets |
| links minimum size | links should have a minimum size |
| 48 x 48dp | 48 × 48 dp |

The 48 × 48 dp recommendation is correctly associated with the accessibility documentation.

However, because your app mainly presents static information, I would treat *touch targets* as a complementary example of accessibility, not as a feature you demonstrated implementing.

**Slide 8 — Accessible UI Styling**

| Currently | Correction |
|---|---|
| constract | contrast |
| ease contrast | improve readability |
| users' differentiation of the information | help users distinguish information |
| User may face difficulties on distinguishing | Users may have difficulty distinguishing |
| in the worst scenarios | in the worst-case scenarios |
| on its own | independently |
| default android color attributes | standard Android theme colour attributes |
| The dark variation | The dark theme |
| Font sizes and spaces | Font sizes and spacing |

**References:** the source *Test your app’s accessibility* is not the most appropriate one to support the implementation of theme colour attributes.

I found a more specific official source for your decision:

[Android Developers — Implement dark theme](https://developer.android.com/develop/ui/views/theming/darktheme)

It provides recommendations about colour attributes associated with themes, including `colorSurface` and `colorOnSurface`.

You can move the accessibility testing reference to the conclusion.

**Academic caution:** your screenshots demonstrate that light and dark themes exist. However, they do not, by themselves, prove that the minimum WCAG values were met. To claim compliance with the contrast criterion, it would be necessary to measure the text and background colour combinations.

**Slides 9 and 10 — UI Constraint #3 (references missing)**

**Recommended title:** `UI Constraint #3 – Internationalisation`

Use Australian spelling with `s` instead of `z`.

| Currently | Correction |
|---|---|
| Internationalization | Internationalisation |
| Where are all the profiles translations? | Where are the translations for the profile? |
| Provide seamless support to different langages | Provide seamless support for different languages |
| synchronise with device’s language | synchronise with the device’s language settings |
| Users from different nationalities | Users who speak different languages |
| cannot understand | may not understand |
| standard android api | standard Android resource system |
| Two extra languages | Two additional languages |

**Technical observation:** you used Android's resource system for internationalisation. It would be more precise to mention the XML resource files rather than say generically that you used an API.

| Directory | Language |
|---|---|
| `res/values/strings.xml` | English (default) |
| `res/values-es/strings.xml` | Spanish |
| `res/values-fr/strings.xml` | French |

You need to include two references that directly support this implementation:

**[Support different languages and cultures](https://developer.android.com/training/basics/supporting-devices/languages)** — Android Developers

Supports the selection of resources according to the configured locale and the need to adapt content to different languages and cultures. Use it in *Constraint goal* and *Impact on end-users*.

**[Localize your app (Views)](https://developer.android.com/topic/architecture/views/resources/localization-views)** — Android Developers

Supports the use of XML resource files and the separation of translated content from the app's logic. Use it in *Design decision*.

Another positive point: your three screenshots show not only the translation of headings and fields, but also the presentation of dates in different languages.

**Slide 11 — Conclusion**

| Currently | Correction |
|---|---|
| The choise made on this project aims | The choices made in this project aim |
| especially considering crucial information | particularly when accessing important information |
| more acurate | more accurate |
| Next steps would include to evaluate | Next steps would include evaluating |
| user experience | the user experience |
| guided test session | guided usability testing sessions |
| how easy is to locate | how easy it is to locate |

The last sentence is also a little confusing because it mixes locating the emergency contact with navigation. Consider addressing more specific indicators:

- Time taken to locate the emergency contact.
- Task completion rate.
- Number of errors.
- User confidence.

**Recommended reference:** move *Test your app’s accessibility* from slide 8 to this slide, associating it with the proposal to conduct future accessibility evaluations.

Academically, I liked the direction of your conclusion: you recognise that more evidence is needed to evaluate your decisions. This avoids confusing a technical implementation with a proven UX improvement.

#### 4. How to reorganise the 10 final references

Because the third constraint changed to internationalisation, I recommend updating the composition of the ten content references, rather than simply adding citations to the old sources.

| Source | Decision |
|---|---|
| Display content edge-to-edge in views | Remove from the main list |
| GridLayout | Retain |
| Make apps more accessible | Retain |
| Responsive/adaptive design with views | Retain |
| Support display cutouts | Remove from the main list |
| Test your app’s accessibility | Retain |
| Use window size classes | Remove from the main list |
| ISO 9241-210 | Retain |
| Norman & Nielsen | Retain |
| W3C — Contrast | Retain |
| Localize your app (Views) | Add |
| Support different languages and cultures | Add |
| Implement dark theme | Add |

This way you retain **10 content references**, plus the Uxcel image reference and the AI use declaration or reference.

If you choose this composition, remove the specific explanation of camera notches and window size classes from slide 4, or retain these sources as additional references. There is no need to artificially limit the list to ten if the assessment requires a minimum of ten.

#### 5. Final citation map by slide

This is the distribution I would use after the adjustments.

| Slide | Source |
|---|---|
| 1 — Cover | Not needed |
| 2 — Introduction | ISO 9241-210 |
| 3 — UX vs. UI | Norman & Nielsen; Uxcel |
| 4 — UI Constraints | Responsive/adaptive design; W3C; Support different languages and cultures |
| 5 — Responsive Layout | Own screenshot |
| 6 — Responsive Layout | GridLayout; Responsive/adaptive design |
| 7 — Accessible UI Styling | W3C; Make apps more accessible |
| 8 — Accessible UI Styling | Make apps more accessible; Implement dark theme |
| 9 — Internationalisation | Own screenshots |
| 10 — Internationalisation | Localize your app; Support different languages and cultures |
| 11 — Conclusion | Test your app’s accessibility |
| 12 — Appendix | All sources used |

With this distribution, all ten content references have a clear purpose in the presentation.

#### 6. Slide 12 — Appendix A

I found the following Harvard formatting issues:

| Issue | Adjustment |
|---|---|
| Apendix | Appendix |
| OpenAI before ISO | Organise alphabetically |
| OpenAI reference ending in `, .` | Complete the entry |
| Uxcel missing | Add |
| Publication titles | Apply italics consistently |
| ISO in the citation and full name in the appendix | Standardise the author's identification |
| Suffixes 2026a–g | Recalculate after adding and removing sources |
| Publication dates | Check the pages' update dates |

**Missing image reference**

Uxcel n.d., *UI design element*, image, Uxcel, viewed 1 December 2026, <https://uxcel.com/glossary/ui-element>.

**AI reference**

A possible entry, subject to the specific assessment instructions:

OpenAI 2026, *ChatGPT (GPT-6.2)*, generative AI tool, viewed 1 December 2026, <https://chatgpt.com/>.

Also keep your `prompts.md` as a separate record of AI use, according to the applicable assessment requirements.

**Be careful with reference years:** during the external consultation for this review, the page *Support different languages and cultures* showed an update in 2025, while *Localize your app (Views)* and *Implement dark theme* showed updates in 2026. Check the *Last updated* field on the pages you actually consulted before finalising the Harvard suffixes. Do not automatically use 2026 for every source.

#### 7. Final submission checklist

*[Originally presented as an interactive checklist; alert icons indicated items of higher academic priority.]*

**Final review — 0 of 15**

- [ ] Correct the subject code on the cover (high priority).
- [ ] Correct the ISO 9241-210 standard number (high priority).
- [ ] Correct the definition of UI vs. UX (high priority).
- [ ] Add the year for Norman and Nielsen (high priority).
- [ ] Correct the contrast reference on slide 7 (high priority).
- [ ] Add the two internationalisation references (high priority).
- [ ] Add Implement dark theme.
- [ ] Move the testing reference to the conclusion.
- [ ] Add Uxcel to the appendix (high priority).
- [ ] Complete the OpenAI reference (high priority).
- [ ] Reorganise the Harvard references and suffixes (high priority).
- [ ] Apply the Australian English grammar corrections.
- [ ] Identify your own screenshots where necessary.
- [ ] Check the readability of the appendix in presentation mode.
- [ ] Check that all citations appear in the final list (high priority).

**My final assessment**

Mate, I would not rebuild any slide. The structure you developed makes sense, especially the strategy of presenting a visual example first, followed by a table with *Constraint goal*, *Impact on end-users* and *Design decision*.

Your emergency contact example also creates a consistent connection between UI, UX and the purpose of the app.

What is missing now is mainly **academic polish, grammatical correction and consistency of references**. I do not consider it necessary to significantly increase the content.

**Review limitations:** I checked the PowerPoint, screenshots, references and relevant external documentation. I did not run the app, measure colour contrast or have access to the current edition of the Kaplan Harvard guide in MyKBS. The proposal to reorganise the ten sources is my recommendation, not an additional assessment requirement.

### 6.2 Final in-text citations and appendix entries

**Student**

Just list the citations I need to add for me, including how the in-text citation and the reference in the appendix should look.

**Assistant**

Mate, these are the citations you need to **add or complete**, considering the current list in your PowerPoint.

#### 1. In-text citations — on the slides

| Slide | Topic | Citation |
|---|---|---|
| 3 | Difference between UI and UX | Norman and Nielsen (1998) |
| 7 | Text contrast | (World Wide Web Consortium n.d.) |
| 8 | Colour attributes and dark theme | Android Developers — *Implement dark theme* |
| 10 | Support for different languages | Android Developers — *Support different languages and cultures* |
| 10 | Implementation of translation resources | Android Developers — *Localize your app (Views)* |
| 11 | Accessibility testing | (Android Developers 2026f) |

Norman and Nielsen, W3C and accessibility testing **are already in your appendix**. You do not need to add those references again.

#### 2. New references to add to the appendix

Considering the replacement of the three old references, as suggested in the previous review:

**Implement dark theme — Slide 8**

In-text: `(Android Developers 2026b)`

Android Developers 2026b, *Implement dark theme*, viewed 2 December 2026, <https://developer.android.com/develop/ui/views/theming/darktheme>.

**Localize your app (Views) — Slide 10**

In-text: `(Android Developers 2026c)`

Android Developers 2026c, *Localize your app (Views)*, viewed 2 December 2026, <https://developer.android.com/topic/architecture/views/resources/localization-views>.

**Support different languages and cultures — Slide 10**

In-text: `(Android Developers 2025)`

Android Developers 2025, *Support different languages and cultures*, viewed 2 December 2026, <https://developer.android.com/training/basics/supporting-devices/languages>.

**Uxcel — Slide 3 (image)**

In-text: `(Uxcel n.d.)`

Uxcel n.d., *UI design element*, image, Uxcel, viewed 1 December 2026, <https://uxcel.com/glossary/ui-element>.

**OpenAI — complete the existing reference**

OpenAI 2026, *ChatGPT (GPT-6.2)*, generative AI tool, viewed 1 December 2026, <https://chatgpt.com/>.

#### 3. Updating the Harvard suffixes

Because we are changing the reference list, the suffixes also need to change.

| Source | Final in-text citation |
|---|---|
| Support different languages and cultures | (Android Developers 2025) |
| GridLayout | (Android Developers 2026a) |
| Implement dark theme | (Android Developers 2026b) |
| Localize your app (Views) | (Android Developers 2026c) |
| Make apps more accessible (Views) | (Android Developers 2026d) |
| Responsive/adaptive design with views | (Android Developers 2026e) |
| Test your app’s accessibility | (Android Developers 2026f) |
| ISO 9241-210 | (ISO 2019) |
| The definition of user experience (UX) | (Norman & Nielsen 1998) |
| Understanding SC 1.4.3 Contrast | (World Wide Web Consortium n.d.) |
| UI design element | (Uxcel n.d.) |

**Important:** this numbering assumes the removal of *Edge-to-edge*, *Display cutouts* and *Window size classes*, including their respective citations on the slides.

I checked the update dates of the three new Android sources again. The language documentation indicates 2025, while the other two indicate 2026. The years of the remaining sources were retained according to your current appendix.
