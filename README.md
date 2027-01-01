# CircuitSetu

CircuitSetu is a high-performance, open-source circuit simulator that brings professional-grade engineering tools to the browser. Combining a C++ engine compiled to WebAssembly (Wasm) with a modern React-based interactive schematic editor, it supports two simulation modes: Analog DC Simulation (MNA) and Digital Logic & Computer Design (DLCD).
Users can design, simulate, analyze, and verify electrical and digital circuits through a responsive workspace with high-performance computation.

## The Vision

Most web simulators struggle with complex nodal analysis as the component count grows. CircuitSetu offloads the heavy mathematical lifting to a WebAssembly (Wasm) module, allowing for near-instantaneous DC analysis, real-time theorem verification and digital logic verification.

Analog DC Simulation
Students can use CircuitSetu to solve and verify: 

- **Fundamental Laws**: Ohm’s Law, KVL, and KCL
- **Network Theorems**: Thevenin’s & Norton’s equivalent circuits, Superposition, and Maximum Power Transfer
- **Nodal Analysis**: Automatic generation and solving of matrix equations

Digital Logic Verification
CircuitSetu also provides a dedicated Digital Logic & Computer Design (DLCD) simulation engine.

- **Combinational & Sequential Logic**: Simulate AND, OR, NOT, NAND, NOR, XOR, XNOR gates, along with SWITCH and LED components.
- **Real-Time Fault Diagnostics**:
   Four-state logic detection covering:
   -HIGH
   -LOW
   -Floating / Z
   -Bus Contention / Short-Circuit
- **Feedback Oscillation Warnings**: Detect problematic feedback behavior during simulation.
- **Automated Truth Tables**: Generate complete 2ⁿ Truth Tables for digital circuits, supporting up to 64 input combinations.
- **Export Options**: Copy generated tables as Markdown or export them as CSV files.
- **Interactive Verification**: Select any truth table row to load its corresponding input switch states onto the live schematic.
  
## Tech-Stack

- **Logic:** C++17, featuring the Eigen3 MNA solver for Analog simulation and a DLCD logic engine for Digital simulation.
- **Runtime:** WebAssembly (Wasm) to run C++ at native speeds in the browser.
- **Bridge:** Emscripten to compile and interface C++ with JavaScript.
- **Frontend:** React / Next.js for a responsive, modular user interface.
- **Canvas:** Custom Pointer Events-based schematic editor supporting 90° orthogonal wire routing, component rotation, and touch interactions.
- **State:** Zustand for lightweight, 100% local circuit data management.
- **Persistence:** JSON & LocalStorage for offline saving.

## Installation

**Prerequisites:**
- [Node.js](https://nodejs.org/en) (v18 or higher)
- [Emscripten SDK](https://emscripten.org/docs/getting_started/downloads.html) (for compiling the C++ engine)

**Run Frontend (Uses pre-compiled WASM in `frontend/public/`)**

```bash
git clone https://github.com/r17e8h/CircuitSetu
cd CircuitSetu/frontend
npm install
npm run dev
```
Open `http://localhost:3000/CircuitSetu` in your browser.

**Build the Engine and run** *(Requires [Emscripten (`emcc`)](https://emscripten.org/) and `eigen3`)*

```bash
cd frontend
npm run build:wasm
npm run dev
```

## How to Use CircuitSetu

CircuitSetu features a responsive, native-feeling workspace that works seamlessly across desktop and mobile browsers, powered by a high-performance C++ WASM engine.

### 1. Select Simulation Mode
* **CircuitSetu features a responsive workspace for desktop and mobile browsers, powered by a high-performance C++ WebAssembly engine.**
* **Select Simulation Mode:**
* Use the mode selector in the top navigation bar to switch between:
* **Analog:** For electrical circuit design and DC simulation using MNA.
* **Digital (DLCD):** For digital logic design, simulation, and truth table verification.
  
### 2. Build Your Circuit
* **Add Components:** * **Desktop:** Drag and drop components from the **Toolbox** sidebar onto the grid. 
  * **Mobile/Tablet:** Tap any component in the Toolbox to drop it onto the canvas. Components will automatically cascade so they don't overlap.Available analog components include Batteries, Resistors, Meters, and Ground. Digital components includes SWITCH, LED, AND OR, NOT, NAND, NOR, XOR and XNOR
* **Move & Arrange:** Click/touch and drag components to reposition them.
Use the + and - buttons to zoom in and out.Rotate components by pressing R on desktop or using the Rotate 90° button in the Properties panel.On mobile, select a component and tap Rotate 90°.
* **Draw Wires:** Click the port (small square) on one component, then click the port on another to connect them with a wire.CircuitSetu supports 90° orthogonal wire routing.
Create mid-wire T-junctions by connecting a wire to the middle of an existing wire. This automatically creates a draggable solder junction node.
On mobile, tap a source pin and then tap the destination pin to create a connection. To branch a wire, tap a pin and then tap the middle of an existing wire. 

### 3. Custom Labels and Tags:
* Use the Label / Tag option in the Properties panel to assign meaningful names to components and signals.

For example:

Inputs: A, B, Cin
Outputs: SUM, CARRY

This makes complex digital circuits easier to understand and verify.
  
### 4. Configure Values and Properties
* Click or tap any component to select it.
* Use the Properties panel to configure component values and settings
* For analog components, set values such as resistance and battery voltage.
* For digital components, configure labels and switch states.
* Use the switch toggle to change digital inputs between 0 and 1.
  
### 5. Run Analog DC Simulation
* Once your circuit is wired (ensure you have a closed loop and a Ground reference!), click **Run Simulation** in the Global Engine panel.
* The C++ (Eigen) backend will instantly construct and solve the Modified Nodal Analysis (MNA) matrix.
* Check the **WASM Telemetry** panel for real-time execution speeds and matrix dimensions.

### 6. Run Digital Logic Simulation and Generate Truth Tables
* Build your digital circuit using logic gates, switches, and LEDs.Assign meaningful input and output labels using the Properties panel.Toggle switches to configure the desired input states.Click **Generate Truth Table**
* CircuitSetu automatically tests all possible input combinations (2ⁿ), supporting up to 64 states.
* View the resulting output combinations and verify the circuit behavior.
  Tap any row in the generated Truth Table to load those input switch states onto the live canvas.
* Use Copy Markdown to copy the generated truth table.Use Export CSV to export the results for external analysis.

### 7. Read the Results
* In Analog mode, inspect voltage and current results using the available meters and simulation interface.
* In Digital mode, observe live logic states through the circuit components and LEDs.
* Review diagnostic warnings for floating signals, bus contention, short circuits, and feedback oscillations.

### Quick Controls

| Action | Desktop | Mobile / Touch |
| :--- | :--- | :--- |
| **Pan Canvas** | Click & Drag empty grid | Touch & Drag empty grid |
| **Select Component** | Left-Click component | Tap component |
| **Delete Component** | Right-Click component | Select component ➔ Tap red `×` |
| **Delete Wire** | Click the wire | Tap the wire |
| **Rotate Component** | R key /Properties button Select ➔ Tap Rotate 90° | Select ➔ Tap Rotate 90° |
| **Branch/ T-Junction** |  Drag or click onto middle of wire | Tap pin ➔ Tap middle of wire |
| **Toggle switch (0/1)** |  Click switch/Properties toggle | Tap switch|
| **Connect components** | Click pin ➔ Click pin   | Tap pin ➔ Tap pin |
| **Zoom In / Out** | Use In/Out | Use In/Out |


<img width="720" height="361" alt="tut" src="https://github.com/user-attachments/assets/8630a646-e194-439b-9841-b7c054aef8de" />

## Contribution

Contributions are welcome! Please feel free to submit a Pull Request.

## Licence

This project is licensed under the GNU General Public License v3.0 (GPL-3.0). This ensures that the software remains free and open-source, and any derivative works must also be shared under the same license.
