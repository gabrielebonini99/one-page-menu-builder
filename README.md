# One Page Menu Builder

A **single-file, zero-dependency** restaurant menu builder built with pure **HTML, CSS, and JavaScript**. Designed to run 100% locally in your browser with no backend, no build step, and no accounts—just open the file, design your menu with a live A4/A5 preview, and print or export.

## ✨ Features

* **Live Split-Screen Editor & Preview**

  * Edit restaurant details, style, categories, and dishes on the left while seeing instant updates on a real-proportion **A4 (210 × 297 mm)** or **A5 (148 × 210 mm)** sheet on the right.

  * **Direct Manipulation:** Click any restaurant name, subtitle, category title, dish, or footer note directly in the preview to jump to its editor field.

  * **Smart Auto-Fit:** Automatically scales content to keep the entire menu cleanly on a single page (both in preview and print).

  * **Zoom & Pan:** Zoom in/out (100%–300%) and drag to inspect typography and alignment details.

  * **Undo / Redo:** Full history stack with keyboard shortcuts (`Ctrl+Z` / `Ctrl+Y` or `Cmd+Z` / `Cmd+Shift+Z`).

  * **Editor UI Themes:** Switch the editor interface between **System**, **Light**, and **Dark** mode.

* **Multi-Language Support (i18n)**

  * **Automatic Language Detection:** Automatically adapts the entire interface, allergen names, demo menu, and standalone HTML export to your browser's preferred language (**Italian** and **English** built in, with English fallback).

  * **Easy to Extend:** Add new languages simply by copying the `en` dictionary inside the `I18N` object and translating the values—missing keys automatically fall back to English.

* **14 Built-in Visual Themes**

  * **Classic & Modern:** *Fine Dining*, *Bistrot Moderno*, *Osteria Rustica*, *Lounge Serale*, *Mediterraneo*, *Giardino Botanico*, *Pasticceria*, *Enoteca*.

  * **Seasonal & Holiday Specials:** *Natale*, *Capodanno*, *San Valentino*, *Pasqua*, *Halloween*, *Carnevale* (complete with custom ornaments and corner decorations).

* **Deep Style Customization**

  * **Page Frames:** 9 styles (*None*, *Single*, *Double*, *Thick*, *Duo*, *Dashed*, *Dotted*, *Rounded*, *Corners*).

  * **Price Leaders:** *None*, *Dotted*, *Dashed*, or *Solid*.

  * **Spacing Controls:** Fine-tune gaps between items, categories, and header (*Small*, *Normal*, *Large*).

  * **Custom Colors & Fonts:** Override colors and fonts individually for title, subtitle, categories, dishes, descriptions, prices, tags, notes, leaders, borders, and accents—or reset to the theme default in one click.

  * **Logo Upload:** Embed your restaurant logo directly (auto-resized client-side for `localStorage` efficiency).

* **Full Menu Management & EU Allergens**

  * Create, rename, reorder, collapse/expand, and delete categories and dishes.

  * Support for **1-column or 2-column** layouts per category and per-category title alignment (*Left*, *Center*, *Right*).

  * Support for single or dual pricing (e.g., glass/bottle or regular/large), currency selection (`€`, `$`, `£`, `CHF`, or hidden), and custom dietary tags (*Vegetarian*, *Gluten-Free*, *New*, etc.).

  * **EU Allergen Compliance (Reg. EU 1169/2011):** Select from the 14 official allergens per dish and automatically generate/toggle the numbered allergen legend in the footer.

* **Print & Export**

  * **Print / Save as PDF:** Clean `@media print` stylesheet removes all editor chrome and outputs a crisp A4 or A5 page.

  * **Standalone HTML Export:** Download a clean, self-contained `.html` file ready to host on a website or link to a QR code.

  * **JSON Backup & Restore:** Export and re-import your entire menu configuration (including custom styles, logo, and dishes).

  * **Automatic Local Storage:** All changes persist automatically in your browser's `localStorage`.

## 🚀 Getting Started

No installation, no `npm`, no server required.

1. Download or clone this repository:

   ```bash
   git clone https://github.com/<your-username>/one-page-menu-builder.git
   ```

2. Open `restaurant_menu_builder.html` directly in any modern web browser (Chrome, Firefox, Edge, Safari).

3. Start customizing your menu!

> **Tip:** To export a PDF, click **Print / Save PDF** (**Stampa / Salva PDF**), choose **"Save as PDF"** as the destination, and enable **Background graphics** so theme colors print accurately.

## 🔒 Privacy & Architecture

* **100% Local-First:** Zero external requests, zero analytics, zero third-party CDNs or fonts.

* **Single-File Distribution:** All HTML, CSS, and vanilla JavaScript live in one portable file (`restaurant_menu_builder.html`).

* **Offline Ready:** Works completely without an internet connection once downloaded.

## 📁 Project Structure

```text
one-page-menu-builder/
├── restaurant_menu_builder.html   # The complete application (HTML + CSS + JS)
└── README.md                      # Project documentation
```

## 🤝 Contributing

Contributions, bug reports, translations, and feature ideas are welcome! Feel free to open an issue or submit a pull request.

When contributing, please keep the project **zero-dependency** and **single-file** so anyone can continue to run it by simply double-clicking the HTML file.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).