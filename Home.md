The script:

```javascript
/**
 * Bacon's Xbox 360 Detection
 *
 * This script detects an Xbox 360 controller (or any gamepad) connected
 * to the browser and displays the pressed buttons and axis values.
 * It uses the Gamepad API.
 *
 * WARNING: Button mappings may vary across browsers and operating systems.
 * Test thoroughly and adjust the xbox360ButtonNames array if necessary.
 */

const xbox360ButtonNames = [
  "A",             // Button 0
  "B",             // Button 1
  "X",             // Button 2
  "Y",             // Button 3
  "LB",            // Button 4
  "RB",            // Button 5
  "LT",            // Button 6 (analog trigger - value between 0 and 1)
  "RT",            // Button 7 (analog trigger - value between 0 and 1)
  "SELECT",        // Button 8 (Back button)
  "START",         // Button 9
  "LEFT STICK",    // Button 10 (pressing the left stick)
  "RIGHT STICK",   // Button 11 (pressing the right stick)
  "DPAD UP",       // Button 12
  "DPAD DOWN",     // Button 13
  "DPAD LEFT",     // Button 14
  "DPAD RIGHT",    // Button 15
  "HOME"           // Button 16 (Xbox Guide button)
];


function updateControllerInfo() {
  const gamepads = navigator.getGamepads();
  const controllerInfoDiv = document.getElementById('controllerInfo');

  if (gamepads) {
    if (gamepads.length > 0) {
      let controllerFound = false;

      for (let i = 0; i < gamepads.length; i++) {
        const gamepad = gamepads[i];
        if (gamepad) {
          controllerFound = true;

          let html = `<p>Controller ${i}: ${gamepad.id}</p>`;

          html += "<p>Buttons:</p><ul>";
          for (let j = 0; j < gamepad.buttons.length; j++) {
            const buttonName = xbox360ButtonNames[j] || `Button ${j}`;

            // Use the button value for analog triggers
            let buttonValue = gamepad.buttons[j].pressed ? 'Pressed' : 'Not Pressed';
            if (buttonName === "LT" || buttonName === "RT") {
                buttonValue = gamepad.buttons[j].value.toFixed(2);  //Show value for analog triggers
            }

            html += `<li>${buttonName}: ${buttonValue}</li>`;
          }
          html += "</ul>";

          html += "<p>Axes:</p><ul>";
          for (let j = 0; j < gamepad.axes.length; j++) {
            html += `<li>Axis ${j}: ${gamepad.axes[j].toFixed(2)}</li>`;
          }
          html += "</ul>";

          controllerInfoDiv.innerHTML = html;
          break;
        }
      }

      if (!controllerFound) {
        controllerInfoDiv.innerHTML = "<p>No controller detected.</p>";
      }
    } else {
      controllerInfoDiv.innerHTML = "<p>No controller detected.</p>";
    }
  } else {
    controllerInfoDiv.innerHTML = "<p>Gamepad API not supported in this browser.</p>";
  }
}

function gameLoop() {
  updateControllerInfo();
  requestAnimationFrame(gameLoop);
}

// Start the game loop when the window has loaded.
window.addEventListener('load', gameLoop);```
