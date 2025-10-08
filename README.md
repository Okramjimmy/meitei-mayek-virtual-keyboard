
---

# Meetei Mayek Visual Keyboard

An interactive, web-based visual keyboard for typing in the Meetei Mayek (Manipuri) script. This tool provides a user-friendly interface with a standard QWERTY layout, mapping English characters to their corresponding Meetei Mayek equivalents. It supports both physical keyboard input and virtual clicks.

![Meetei Mayek Keyboard Screenshot](./screenshot.png)
*(Suggestion: Take a screenshot of your application and save it as `screenshot.png` in the root directory for this image to display)*

## ✨ Features

-   **Interactive Visual Keyboard:** Clickable keys on the screen that mirror a physical keyboard layout.
-   **Physical Keyboard Support:** Type directly using your computer's keyboard.
-   **Shift & Caps Lock Functionality:** Access alternate characters and vowel signs easily.
-   **Bilingual Mode:** Instantly switch between typing in Meetei Mayek and standard English (Latin script).
-   **Copy to Clipboard:** A convenient one-click button to copy the typed text.
-   **Responsive Design:** Works smoothly on desktops, tablets, and mobile devices.
-   **Zero Installation:** Runs directly in any modern web browser. No setup required.

## 🚀 Live Demo

You can try the keyboard live by opening the `[Demo](https://meiteimayekkeyboard.okram.co.in/)` file in your browser.

## 📋 How to Use

1.  **Open the Application:** Launch the `index.html` file in a web browser.
2.  **Start Typing:** Use your physical keyboard or click the keys on the virtual keyboard to type in Meetei Mayek.
3.  **Access Alternate Characters:**
    -   Hold the `Shift` key to temporarily access the upper characters on the keys.
    -   Press `Caps Lock` to lock the keyboard in the "shift" state.
4.  **Switch to English:** Click the **EN** button at the top right of the text area to switch to English typing mode. Click **MM** to switch back to Meetei Mayek.
5.  **Copy Text:** Once you are done typing, click the **Copy** button to copy all the content from the text area to your clipboard.

## ⌨️ Key Mappings

The keyboard follows a phonetic mapping based on the QWERTY layout.

### Main Characters (Consonants & Vowels)

| Key | Normal Character | Shift Character |
| :-- | :--------------: | :-------------: |
| `Q` |        ꯡ         |        ꯛ         |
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
| `Z` |     *(none)*     |        ꯉ         |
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

### Special Combinations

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
-   **[Tailwind CSS](https://tailwindcss.com/)** - For styling and responsive design.
-   **[Google Fonts](https://fonts.google.com/)** - Using `Inter` for UI and `Noto Sans Meetei Mayek` for script rendering.

## 💻 How to Run Locally

This is a static web project and requires no special setup.

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/meetei-mayek-keyboard.git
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
