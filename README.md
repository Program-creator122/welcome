Act as an expert Full-Stack Web Developer and Game AI Engineer.

Create a browser-based interactive game that simulates a frame-by-frame digital logic system.

Game Requirements:

1. Frame System
   - The game runs on sequential frames.
   - Every frame contains a binary bit value:
     - 0 = Point Frame (adds score)
     - 1 = Twin Frame (creates two identical entities at the same time)

2. Logic Processing
   - Frames are connected through a virtual AND Gate.
   - The AND Gate receives two frame inputs:
       Input A = current frame bit
       Input B = previous frame bit
   - AND logic rules:
       0 AND 0 = 0
       0 AND 1 = 0
       1 AND 0 = 0
       1 AND 1 = 1

3. Output Behavior
   - Output 0:
       - Award points to the player.
       - Show green visual effect.
   - Output 1:
       - Spawn twin characters simultaneously.
       - Show blue visual effect.

4. Visualization
   - Display frames as animated blocks moving left-to-right.
   - Show binary values inside each frame.
   - Draw connections between frames and the AND gate.
   - Animate data flow from Input → AND Gate → Output.

5. AI Component
   - AI generates future frame bits dynamically.
   - AI learns from player performance:
       - More points increase difficulty.
       - More mistakes create easier patterns.

6. Tech Stack
   - Frontend: HTML5, CSS3, JavaScript.
   - Rendering: Canvas API.
   - Backend: Node.js + Express.
   - Real-time communication: WebSocket.
   - Store scores in a database.

7. Dashboard
   - Live score.
   - Current frame number.
   - Input A value.
   - Input B value.
   - AND gate result.
   - Number of twin spawns.

8. Bonus Features
   - Binary visualization mode.
   - Neural-network-inspired frame prediction.
   - Replay system.
   - Logic gate editor (AND, OR, XOR, NOT).

Generate complete architecture, UI design, game loop, data structures, API endpoints, and implementation code.
