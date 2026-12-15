
---

# Meetei Mayek Visual Keyboard

An interactive, web-based visual keyboard for typing in the Meetei Mayek (Manipuri) script. This tool provides a user-friendly interface with a standard QWERTY layout, mapping English characters to their corresponding Meetei Mayek equivalents. It supports both physical keyboard input and virtual clicks.

![Meetei Mayek Keyboard Screenshot](./screenshot.png)
*(Suggestion: Take a screenshot of your application and save it as `screenshot.png` in the root directory for this image to display)*

## ✨ Features

-   **Two typing modes:** *Layout* (fixed key-to-letter map) and *Phonetic* (type Roman letters such as `k`, `ng`, `ou`, `k'`, based on [Lexilogos](https://www.lexilogos.com/keyboard/meitei.htm)), plus plain *English*.
-   **Complete character set:** all 56 letters, lonsum, vowel signs, symbols and 10 digits of the Unicode block U+ABC0–ABFF (the previously missing `ꯡ` NGOU LONSUM is now on `Shift+Z`).
-   **Character chart:** every character with its name, code point and shortcut key; click to insert.
-   **Real editing:** insertion at the caret, native undo/redo, Backspace/Enter/Tab, Ctrl/Cmd shortcuts no longer swallowed.
-   **Virtual keyboard:** tap keys on screen, sticky Shift, Caps Lock, apun / cheikhei / lum iyek / nung helper keys; the OS keyboard stays hidden on phones.
-   **Tools:** copy, clear, undo, download `.txt`, font size slider, autosaved draft, dark / light theme.
-   **Zero dependencies:** a single `index.html`, no build step (only Google Fonts for the Noto Sans Meetei Mayek font).

## 🚀 Live Demo

You can try the keyboard live by opening the [Demo](https://meiteimayekkeyboard.okram.co.in/) file in your browser.

## 📋 How to Use

1.  **Open the Application:** Launch the `index.html` file in a web browser.
2.  **Start Typing:** Use your physical keyboard or click the keys on the virtual keyboard to type in Meetei Mayek.
3.  **Access Alternate Characters:**
    -   Hold the `Shift` key to temporarily access the upper characters on the keys.
    -   Press `Caps Lock` to lock the keyboard in the "shift" state.
4.  **Pick a mode:** use the **Layout / Phonetic / English** switch above the editor.
5.  **Copy Text:** Once you are done typing, click the **Copy** button to copy all the content from the text area to your clipboard.

## ⌨️ Key Mappings

### Layout mode (normal / Shift)

| Key | Normal | Shift | Key | Normal | Shift |
| :-- | :----: | :---: | :-- | :----: | :---: |
| `Q` | ꯪ | ꯛ | `A` | ꯥ | ꯑ |
| `W` | ꯋ | – | `S` | ꯁ | – |
| `E` | ꯦ | ꯩ | `D` | ꯗ | ꯙ |
| `R` | ꯔ | – | `F` | ꯐ | – |
| `T` | ꯇ | ꯊ | `G` | ꯒ | ꯘ |
| `Y` | ꯌ | ꯠ | `H` | ꯍ | ꯢ |
| `U` | ꯨ | ꯎ | `J` | ꯖ | ꯓ |
| `I` | ꯤ | ꯏ | `K` | ꯀ | ꯈ |
| `O` | ꯣ | ꯧ | `L` | ꯂ | ꯜ |
| `P` | ꯄ | ꯞ | `Z` | ꯉ | ꯡ |
| `X` | ꯭ (apun) | – | `C` | ꯆ | – |
| `B` | ꯕ | ꯚ | `N` | ꯅ | ꯟ |
| `M` | ꯃ | ꯝ | `.` | ꯬ (lum iyek) | `>` |
| `\` | `\` | ꯫ (cheikhei) | `-` | `-` | ꯭ |

Digits `0-9` give ꯰-꯹ (Shift gives the usual symbols). Keys with no Meetei letter type normal Latin punctuation. Keys marked "–" use the normal letter with Shift.

### Phonetic mode

| Type | Get | Type | Get |
| :-- | :-: | :-- | :-: |
| `k s l m p n c t` | ꯀ ꯁ ꯂ ꯃ ꯄ ꯅ ꯆ ꯇ | `K T P J G D B` | ꯈ ꯊ ꯐ ꯓ ꯘ ꯙ ꯚ |
| `w y h r b j d g` | ꯋ ꯌ ꯍ ꯔ ꯕ ꯖ ꯗ ꯒ | `U I E` | ꯎ ꯏ ꯑ |
| `ng` | ꯉ | `o i a e u` | ꯣ ꯤ ꯥ ꯦ ꯨ |
| `ou` / `ei` | ꯧ / ꯩ | `M` | ꯪ |
| `k' l' m' p' n' t' ng' i'` | ꯛ ꯜ ꯝ ꯞ ꯟ ꯠ ꯡ ꯢ | `x` / `\|` / `~` | ꯭ / ꯫ / ꯬ |

## 🛠️ Tech Stack

-   **HTML5**
-   **CSS3**
-   **JavaScript (ES6+)**
-   **[Google Fonts](https://fonts.google.com/)** - Using `Inter` for UI and `Noto Sans Meetei Mayek` for script rendering.

## 💻 How to Run Locally

This is a static web project and requires no special setup.

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/Okramjimmy/meetei-mayek-keyboard.git
    ```
2.  **Navigate to the directory:**
    ```bash
    cd meetei-mayek-keyboard
    ```
3.  **Open the file:**
    Simply open the `index.html` file in your favorite web browser (e.g., Chrome, Firefox, Safari).

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/your-username/meetei-mayek-keyboard/issues).

1.  **Fork** the project.
2.  Create your feature branch (`git checkout -b feature/AmazingFeature`).
3.  Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4.  Push to the branch (`git push origin feature/AmazingFeature`).
5.  Open a **Pull Request**.

## 🧑‍💻 Creator

Designed & Developed by **Okram Jimmy Singh**.

## 📄 License

This project is licensed under the MIT License. See the `LICENSE` file for details.
