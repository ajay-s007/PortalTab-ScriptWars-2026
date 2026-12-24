# PortalTab — Script Wars 2026 Task 03

A two-window physics sandbox built with pure HTML, CSS and Vanilla JavaScript. Open the same page in two browser windows and place them side-by-side to test cross-window ball handoff.

## Live Demo
https://portaltab-scriptwars-2026.netlify.app/

## Features
- Animated ball using `requestAnimationFrame` and delta time.
- Click-and-flick ball interaction and Launch button.
- Automatic peer discovery using `BroadcastChannel`.
- Window geometry broadcasts using `screenX`, `screenY`, `innerWidth`, and `innerHeight`.
- Horizontal left/right portal detection for adjacent windows.
- Ball handoff preserves velocity and maps vertical position through desktop coordinates.
- Connected portal edges glow.
- Heartbeat timeout removes stale peers after approximately 1.5 seconds.
- Reset / Spawn Ball control.
- No frameworks, physics engines, or external libraries.

## Run locally
Open `index.html` in two separate browser windows. Place them side-by-side on the desktop. Both windows must use the same origin for `BroadcastChannel` communication; use the deployed URL or a local web server.

## How to test
1. Open the same URL in two browser windows.
2. Place the windows side-by-side with a small shared vertical overlap.
3. Wait for each HUD to show `Peer: connected`.
4. Drag the ball to flick it toward the connected edge, or use Launch.
5. Close one window and verify that the other returns to `Peer: searching` after the heartbeat timeout.
6. Use Reset / Spawn Ball if needed.

## Data sent over BroadcastChannel

Window presence messages contain:
- `type`: `hello` or `heartbeat`
- `from`: unique window ID
- `bounds`: `{ id, x, y, width, height, timestamp }`
- `at`: message timestamp

A handoff message contains:
- `type`: `handoff`
- `from` and `to`: sender and receiver window IDs
- `token`: unique transfer token to prevent duplicate receipt
- `ball`: `{ x, y, vx, vy }`

## README Questions
Q1. How is the ball position preserved during handoff?

The sender calculates the ball's desktop vertical position:

const desktopY = own.y + ball.y;
const peerY = desktopY - other.y;

The received Y position is adjusted relative to the receiver window. The ball's velocity ("vx", "vy") is preserved during transfer.

Q2. What happens at the portal edge, and how are duplicate handoffs prevented?

"transferIfNeeded()" checks whether the ball is moving outward through a connected portal edge.

- Sets "handoffLock" before sending the message.
- Sends one transfer message with a unique token.
- Freezes the sender's ball at the edge.
- The receiver stores received tokens in "receivedTokens" and ignores duplicates.
- Sender lock and cooldown prevent repeated handoffs.

## Evidence

Add screenshots or a short screen recording showing:

1. Two windows detected and connected.
2. Ball handoff from left window to right window.
3. Ball handoff from right window to left window.
4. Peer status after closing one window.

## Technologies

HTML5 · CSS3 · Vanilla JavaScript · Canvas · BroadcastChannel API · requestAnimationFrame · Window Geometry API
