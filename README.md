
---

# Meetei Mayek Visual Keyboard

An interactive, web-based visual keyboard for typing in the Meetei Mayek (Manipuri) script. This tool provides a user-friendly interface with a standard QWERTY layout, mapping English characters to their corresponding Meetei Mayek equivalents. It supports both physical keyboard input and virtual clicks.

![Meetei Mayek Keyboard Screenshot](./screenshot.png)
*(Suggestion: Take a screenshot of your application and save it as `screenshot.png` in the root directory for this image to display)*

## ✨ Features

-   **Complete character set:** Every character of the Unicode Meetei Mayek (`U+ABC0–U+ABF9`) and Meetei Mayek Extensions (`U+AAE0–U+AAF6`) blocks.
-   **Interactive Visual Keyboard:** Clickable keys that mirror a physical keyboard, with a separate Extensions layer.
-   **Character Chart:** All characters grouped by type, with names and key combinations. Click to insert.
-   **Physical Keyboard Support:** Types at the cursor, and browser shortcuts such as copy and paste keep working.
-   **Shift, Caps Lock and Alt/AltGr:** Access alternate characters, vowel signs and extension letters.
-   **Bilingual Mode:** Switch between Meetei Mayek and English.
-   **Editor tools:** Copy, clear, text size, character count and automatic saving in the browser.
-   **Light and dark themes**, with a layout that fits phones.
-   **Zero Installation:** A single HTML file. No build step.

## 🚀 Live Demo

You can try the keyboard live by opening the [Demo](https://meiteimayekkeyboard.okram.co.in/) file in your browser.

## 📋 How to Use

1.  **Open the Application:** Launch the `index.html` file in a web browser.
2.  **Start Typing:** Use your physical keyboard or click the keys on the virtual keyboard to type in Meetei Mayek.
3.  **Access Alternate Characters:**
    -   Hold the `Shift` key to temporarily access the upper characters on the keys.
    -   Press `Caps Lock` to lock the keyboard in the "shift" state.
4.  **Extension letters:** Hold `Alt` / `Option` (or `AltGr`), or choose **Extensions** above the keyboard.
5.  **Switch to English:** Use the **Meetei Mayek / English** toggle above the text area.
6.  **Copy Text:** Click **Copy** to copy everything to your clipboard.

## ⌨️ Key Mappings

The keyboard follows a phonetic mapping based on the QWERTY layout.

### Main Characters (Consonants & Vowels)

| Key | Normal Character | Shift Character |
| :-- | :--------------: | :-------------: |
| `Q` |        ꯪ         |        ꯛ         |
| `W` |        ꯋ         |     *(none)*      |
| `E` |        ꯦ         |        ꯩ         |
| `R` |        ꯔ         |     *(none)*      |
| `T` |        ꯇ         |        ꯊ         |
| `Y` |        ꯌ         |        ꯠ         |
| `U` |        ꯨ         |        ꯎ         |
| `I` |        ꯤ         |        ꯏ         |
| `O` |        ꯣ         |        ꯧ         |
| `P` |        ꯄ         |        ꯞ         |
| `A` |        ꯥ         |        ꯑ         |
| `S` |        ꯁ         |     *(none)*      |
| `D` |        ꯗ         |        ꯙ         |
| `F` |        ꯐ         |     *(none)*      |
| `G` |        ꯒ         |        ꯘ         |
| `H` |        ꯍ         |        ꯢ         |
| `J` |        ꯖ         |        ꯓ         |
| `K` |        ꯀ         |        ꯈ         |
| `L` |        ꯂ         |        ꯜ         |
| `Z` |        ꯡ         |        ꯉ         |
| `C` |        ꯆ         |     *(none)*      |
| `B` |        ꯕ         |        ꯚ         |
| `N` |        ꯅ         |        ꯟ         |
| `M` |        ꯃ         |        ꯝ         |

### Numbers & Symbols

| Key     | Normal Character | Shift Character      |
| :------ | :--------------: | :------------------: |
| `1`     |        ꯱         |          !           |
| `2`     |        ꯲         |          @           |
| `3`     |        ꯳         |          #           |
| `4`     |        ꯴         |          $           |
| `5`     |        ꯵         |          %           |
| `6`     |        ꯶         |          ^           |
| `7`     |        ꯷         |          &           |
| `8`     |        ꯸         |          *           |
| `9`     |        ꯹         |          (           |
| `0`     |        ꯰         |          )           |
| `-`     |        -         | **Apun** (Consonant Joiner) `꯭` |
| `\`     |        \         | **Cheikhei** (Full Stop) `꯫` |
| `.`     |        ꯬         |          >           |

### Extensions (hold `Alt` / `AltGr`)

| Key | Normal | Shift | Key | Normal | Shift |
| :-- | :----: | :---: | :-- | :----: | :---: |
| `E` | ꫠ | | `A` | ꫭ | ꫯ |
| `O` | ꫡ | | `I` | ꫫ | |
| `C` | ꫢ | | `U` | ꫬ | |
| `N` | ꫣ | ꫨ | `W` | ꫮ | |
| `T` | ꫤ | ꫥ | `H` | ꫵ | ꫱ |
| `D` | ꫦ | ꫧ | `M` | ꫶ | |
| `S` | ꫩ | ꫪ | `J` | ꫲ | |
| `.` | ꫰ | | `R` | ꫳ | ꫴ |

### Special Combinations

-   **Final consonants (Lonsum):** Type a consonant, then `'`. For example `k` `'` gives `ꯛ`. Works for ꯀ ꯂ ꯃ ꯄ ꯅ ꯇ ꯉ ꯏ.

-   **Apun (꯭):** To join two consonants, press `Shift` + `-`. This character is used to create consonant conjuncts (e.g., `ꯄ` + `꯭` + `ꯔ` = `ꯄ꯭ꯔ`).
-   **Vowel Sounds (Atiyadagi Thokpa):** Independent vowel sounds are formed by first typing `ꯑ` (`Shift` + `A`) and then adding the desired vowel sign keystroke.
    -   `ꯑ` + `ꯥ` (`a`)
    -   `ꯑ` + `ꯦ` (`e`)
    -   `ꯑ` + `ꯩ` (`E`)
    -   ...and so on.

## 🛠️ Tech Stack

-   **HTML5**
-   **CSS3**
-   **JavaScript (ES6+)**
-   **[Google Fonts](https://fonts.google.com/)** - Using `Inter` for UI and `Noto Sans Meetei Mayek` for script rendering.

## 💻 How to Run Locally

This is a static web project and requires no special setup.

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/Okramjimmy/meitei-mayek-virtual-keyboard.git
    ```
2.  **Navigate to the directory:**
    ```bash
    cd meitei-mayek-virtual-keyboard
    ```
3.  **Open the file:**
    Simply open the `index.html` file in your favorite web browser (e.g., Chrome, Firefox, Safari).

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/Okramjimmy/meitei-mayek-virtual-keyboard/issues).

1.  **Fork** the project.
2.  Create your feature branch (`git checkout -b feature/AmazingFeature`).
3.  Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4.  Push to the branch (`git push origin feature/AmazingFeature`).
5.  Open a **Pull Request**.

## 🧑‍💻 Creator

Designed & Developed by **Okram Jimmy Singh**.

## 📄 License

This project is licensed under the MIT License. See the `LICENSE` file for details.
