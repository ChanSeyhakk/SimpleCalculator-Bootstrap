# SimpleCalculator-Bootstrap

A clean, responsive calculator web application built with HTML, CSS, and JavaScript using Bootstrap 5.3.8.

![Calculator](https://img.shields.io/badge/Calculator-Web%20App-blue?style=flat-square)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3.8-7952B3?style=flat-square)
![License](https://img.shields.io/badge/License-Open%20Source-green?style=flat-square)

## 🚀 Live Demo

Visit the live calculator here: [SimpleCalculator-Bootstrap](https://chanseyhakk.github.io/SimpleCalculator-Bootstrap/)

## ✨ Features

- **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
- **Basic Arithmetic Operations**
  - Addition (+)
  - Subtraction (−)
  - Multiplication (×)
  - Division (÷)
  - Percentage (%)
- **User-Friendly Controls**
  - Clear (C) - Clears the entire display
  - Backspace (⌫) - Deletes the last character
  - Decimal point support
  - Calculate (=) - Computes the result
- **Modern UI**
  - Bootstrap 5.3.8 styling
  - Color-coded buttons for better usability
  - Dark card design with info header
  - Responsive grid layout
  - Shadow effects and rounded corners

## 📁 Project Structure

```
SimpleCalculator-Bootstrap/
└── index.html          # Main application file (HTML + CSS + JavaScript)
```

## 💻 Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Bootstrap 5.3.8 framework
- **JavaScript (Vanilla)** - Button functionality and calculations
- **Bootstrap 5.3.8** - Responsive framework via CDN

## 🎮 How to Use

1. **Enter Numbers** - Click number buttons (0-9) to enter values
2. **Select Operation** - Choose an operation (+, −, ×, ÷, %)
3. **Enter More Numbers** - Input the second number
4. **Calculate** - Click the "=" button to see the result
5. **Clear** - Use the "C" button to start a new calculation
6. **Undo** - Use the "⌫" button to delete the last character

### Example Calculations
- `5 + 3 =` → `8`
- `10 ÷ 2 =` → `5`
- `7 × 8 =` → `56`
- `100 - 25 =` → `75`
- `50 % 3 =` → `2`

## 🛠️ Installation

Simply clone the repository and open `index.html` in your web browser:

```bash
git clone https://github.com/ChanSeyhakk/SimpleCalculator-Bootstrap.git
cd SimpleCalculator-Bootstrap
# Open index.html in your browser
```

No additional dependencies or build process required!

## 📝 Code Overview

### JavaScript Functions

- **`pressButton(value)`** - Appends a digit or operator to the display
- **`calculate()`** - Evaluates the mathematical expression using `eval()`
- **`clearDisplay()`** - Resets the display to empty
- **`backSpace()`** - Removes the last character from the display

### HTML Structure

The calculator uses Bootstrap's grid system:
- Centered layout with responsive columns
- Card component for the calculator frame
- Button groups organized in a 3-column layout
- Readonly input field for displaying calculations

## 🎨 Button Colors

| Button Type | Color | Purpose |
|-----------|-------|---------|
| Numbers (0-9) | Light Gray | Input digits |
| Operators (+, −, ×, ÷, %) | Warning (Yellow) | Mathematical operations |
| Clear (C) | Dark | Clear display |
| Backspace (⌫) | Danger (Red) | Delete last input |
| Equals (=) | Success (Green) | Calculate result |

## ⚠️ Technical Notes

- Uses JavaScript's `eval()` function for calculation
- All styling is from Bootstrap CDN (no local CSS file)
- No backend or database required
- Works offline once the page is loaded

## 🔄 Browser Compatibility

- Chrome (Latest)
- Firefox (Latest)
- Safari (Latest)
- Edge (Latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📦 Dependencies

- Bootstrap 5.3.8 (loaded via CDN)
- No external JavaScript libraries required

## 🎯 Future Enhancements

Potential improvements for future versions:
- [ ] History of calculations
- [ ] Scientific calculator mode
- [ ] Keyboard input support
- [ ] Dark/Light theme toggle
- [ ] Sound effects on button press
- [ ] Error handling for invalid expressions
- [ ] Memory functions (M+, M-, MR, MC)

## 👨‍💻 Author

**ChanSeyhakk** - [GitHub Profile](https://github.com/ChanSeyhakk)

## 📄 License

This project is open source and available for personal and educational use.

## 🤝 Contributing

Feel free to fork this repository and submit pull requests for any improvements!

---

**Enjoy calculating! 🧮**
