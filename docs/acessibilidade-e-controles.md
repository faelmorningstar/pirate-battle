# Acessibilidade, responsividade e assets

> Detalhes movidos do README principal (texto original preservado, em inglês). Para a visão geral do projeto, veja o [README](../README.md).

## Accessibility and responsive behaviour

- Semantic buttons, labels, visible focus outlines and status messages.
- Menu tabs use tab roles and selected state.
- Score, hull, time and pause state are presented in the HTML HUD as well as visually in the canvas.
- The Pixi canvas resizes with its container and caps device resolution at 2x.
- Desktop keyboard and mobile touch controls are both available.
- Touch phones/tablets use a fixed circular joystick at the lower left: drag in any direction to steer and move in 360 degrees. A circular 18% dead zone stops movement; beyond it, displacement smoothly scales speed up to the existing 220 pixels/second. Heading follows the shortest angular path with a mobile-only exponential response (12/s); releasing, pausing, losing focus or resizing returns the knob to center. Three separate fire buttons remain available for simultaneous movement/fire. The focused joystick also accepts arrow keys; desktop W/A/D and its layout remain unchanged. Pointer capture and safe-area spacing are used, without new assets or balance changes.

## Assets

Official assets are served locally from `public/assets/pirate-battle/`: ships, interface, arena tiles, cannonballs, a static explosion, ten sound effects and the supplied Jungle Gaming logo. The small accessible logo appears only below Home's main content. See that folder's [README](../public/assets/pirate-battle/README.md) for origin and individual uses. Graphics fallbacks keep the arena playable when visual assets fail. Audio unlocks from player gestures and has a persistent accessible mute control.

