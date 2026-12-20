# PortalTab — Script Wars 2026 Task 03

A two-window physics sandbox built with pure HTML, CSS and Vanilla JavaScript. Open the same page in two browser windows and place them side-by-side to test cross-window ball handoff.

## Live Demo
Add your Netlify URL here after deployment.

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

### Q1. What exact values are sent when the ball crosses over? How is vertical alignment adjusted?

The handoff message sends `from`, `to`, a unique `token`, and `ball: { x, y, vx, vy }`. The sender converts its ball center into desktop coordinates using its window bounds. It then subtracts the receiving window's desktop origin to calculate the receiving local `y` coordinate. The calculation is in `transferIfNeeded()`:

```js
const desktopY = own.y + ball.y;
const peerY = desktopY - other.y;
```

The received position is clamped to the receiver viewport, while `vx` and `vy` are preserved.

### Q2. What happens at the portal edge, and how are duplicate handoffs prevented?

`transferIfNeeded()` checks that the ball is moving outward through a connected edge. It sets `handoffLock` before sending the message, posts one transfer with a unique token, and freezes the sender's ball at the edge. The receiver stores received tokens in `receivedTokens` and ignores duplicate tokens. The sender lock and cooldown prevent repeated messages from the same crossing.

## Evidence
Add screenshots or a short screen recording showing:
- Two windows detected and connected.
- Ball handoff from left window to right window.
- Ball handoff from right window to left window.
- Peer status after closing one window.

## Technologies
HTML5 · CSS3 · Vanilla JavaScript · Canvas · BroadcastChannel API · requestAnimationFrame · Window Geometry API
