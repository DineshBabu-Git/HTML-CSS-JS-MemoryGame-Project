


# Memory Game (HTML, CSS & JavaScript)

A simple card-matching memory game built with vanilla HTML, CSS, and JavaScript.  
Players flip cards to reveal emojis and try to match all pairs.

------------------------------------------------------------------------------------------------------

## Features

- Clean and responsive UI.
- Emoji-based cards (easily customizable to images or other icons).
- Card flip animation using CSS 3D transforms.
- Shuffle logic for randomizing cards each game.
- Win detection with a simple alert when all pairs are matched.
- Reset button to restart the game anytime.

------------------------------------------------------------------------------------------------------

## Setup & Installation

1. **Clone or download** this repository to your local machine.
2. Make sure you have a modern web browser (Chrome, Firefox, Edge, etc.).
3. **Open `index.html`** in your browser.  
   No additional setup or server is required since it runs purely on the client side.

------------------------------------------------------------------------------------------------------

## How to Play

1. Click on any card to flip it and reveal the emoji underneath.
2. Click another card:
   - If it matches the first card, both cards remain face-up (matched).
   - If it does not match, both cards flip back after a short delay.
3. Continue flipping and matching cards until all pairs are found.
4. When all pairs are matched, a **"You Won!"** message will appear.
5. Click the **Reset Game** button anytime to shuffle and start a new game.

------------------------------------------------------------------------------------------------------

## Customization

- **Change Card Faces:** Modify the `emojis` array in the `<script>` section of `index.html` to use different emojis or even images.
- **Number of Cards:** Add more pairs to the `emojis` array for a bigger challenge. Make sure each symbol appears **exactly twice**.
- **Styling:** Tweak styles in the `<style>` section for colors, card sizes, and animations.

------------------------------------------------------------------------------------------------------

## Technologies Used

- **HTML5** for structure.
- **CSS3** for layout and card flip animations.
- **Vanilla JavaScript** for shuffle logic, game logic, and DOM manipulation.

------------------------------------------------------------------------------------------------------

## License

This project is open-source and free to use for educational and personal projects.

------------------------------------------------------------------------------------------------------
