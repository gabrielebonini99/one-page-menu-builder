# 🍽️ One Page Menu Builder

**One Page Menu Builder** is a free, open-source, *zero-dependency* web application (a single HTML file) that allows restaurateurs, bars, bistros, and event organizers to create, customize, and print professional single-page menus (**A4** or **A5**) in minutes.

It runs entirely in the browser with no need for servers, sign-ups, or external databases: all data is saved locally on your device.

## ✨ Key Features

### 🎨 Design & Themes

* **8 Classic Themes:** *Classic Fine Dining*, *Modern Bistro*, *Rustic Osteria*, *Evening Lounge*, *Mediterranean*, *Botanical Garden*, *Pastry Shop*, and *Wine Bar*.

* **6 Special / Holiday Themes:** *Christmas*, *New Year's Eve*, *Valentine's Day*, *Easter*, *Halloween*, and *Carnival* (complete with ornaments and corner decorations).

* **Advanced Customization:** freely customize colors (background, titles, categories, dishes, descriptions, prices, tags, lines, frames, and separators) and fonts (Palatino, Georgia, Garamond, Modern Sans, Trebuchet, Typewriter, Script).

* **Flexible Layout:** choose between **A4 (210 × 297 mm)** and **A5 (148 × 210 mm)** formats, 9 frame styles, 4 dish/price separator styles, and fine-grained spacing controls.

* **Interface Theme:** supports light, dark, and system themes for the editor.

### 📝 Intuitive & Powerful Editor

* **Live Preview:** every change is instantly reflected on the sheet. You can also click directly on names, categories, dishes, or notes in the preview to edit them on the fly.

* **Automatic Page Fitting:** the app automatically calculates proportions to fit the menu onto a single page and prevents changes that would cause the content to overflow.

* **Category & Dish Management:** add, edit, reorder, and remove categories (1 or 2 columns) and dishes with optional dual pricing (e.g., `14.00, 18.00`), descriptions, and custom tags.

* **Allergen Management (EU Reg. 1169/2011):** select from the 14 official allergens for each dish with automatic generation of a numbered legend in the footer.

* **Venue Logo:** upload PNG, JPEG, or WebP images (automatically resized to optimize storage space).

* **History & Navigation:** full **Undo/Redo** support via buttons or keyboard shortcuts (`Ctrl+Z` / `Ctrl+Y`), plus **Zoom** and a hand tool to pan around the zoomed sheet.

### 📤 Export & Backup

* **Print / Save as PDF:** optimized `@media print` stylesheet for clean printing without any editor UI elements.

* **Standalone HTML Export:** generates a self-contained, lightweight `.html` file ready to upload to the restaurant's website or link from a QR code.

* **JSON Backup & Restore:** export and import the entire menu in an open JSON format to archive, share, or reopen it later.

* **Auto-Save:** progress is automatically saved to `localStorage`.

## 🚀 Getting Started

No installation or build step is required.

1. Clone the repository or download the `one-page-menu-builder.html` file.

   ```bash
   git clone https://github.com/your-username/one-page-menu-builder.git
   ```

2. Open `one-page-menu-builder.html` in any modern browser (Chrome, Firefox, Edge, Safari).

3. Start customizing your menu from the *Osteria della Torre* example, or click **Clear All** in the *Export* tab to start with a blank sheet.

## 🗂️ Project Structure

```text
.
├── one-page-menu-builder.html   # Complete application (HTML, CSS, and Vanilla JS)
└── README.md                    # Project documentation
```

## 🔒 Privacy & Security

* **100% Client-Side:** no data, images, or menus ever leave your computer.

* **Sanitization:** all imported JSON data and entered text are handled safely via DOM APIs (`textContent`) and HTML escaping during export to prevent XSS vulnerabilities.

## 🤝 Contributing

Contributions are welcome! If you have ideas for new themes, visual improvements, translations, or bug fixes:

1. **Fork** the repository.

2. Create a branch for your change (`git checkout -b feature/new-theme`).

3. Commit your changes (`git commit -m 'Added new theme'`).

4. Push the branch (`git push origin feature/new-theme`).

5. Open a **Pull Request**.

## 📄 License

This project is distributed under the **MIT** License. Feel free to use, modify, and distribute it, including for commercial purposes.