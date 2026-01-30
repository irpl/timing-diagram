# Timing Diagram Generator

A clean, minimal web-based tool for visualizing logic gate timing diagrams. Built to help students, engineers, and hobbyists understand how digital logic gates operate over time.

## Features

- **6 Logic Gates**: AND, OR, NAND, NOR, XOR, XNOR
- **Interactive Inputs**: Enter custom binary sequences for inputs A and B
- **Real-time Visualization**: Instantly generate timing diagrams showing input and output waveforms
- **Clean Interface**: Minimalist brutalist design with monospace fonts for technical clarity
- **Input Validation**: Ensures valid binary inputs and matching sequence lengths

## Usage

1. Open [index.html](index.html) in any modern web browser
2. Enter binary sequences for **INPUT A** (e.g., `01001010`)
3. Enter binary sequences for **INPUT B** (e.g., `00110011`)
4. Select a **GATE TYPE** from the dropdown
5. Click **GENERATE DIAGRAM** to visualize the timing diagram

The diagram displays three waveforms:
- **A**: First input signal
- **B**: Second input signal
- **Q**: Output signal (result of the logic operation)

## Logic Gate Operations

| Gate | Operation | Description |
|------|-----------|-------------|
| AND  | A · B     | Output is 1 only when both inputs are 1 |
| OR   | A + B     | Output is 1 when at least one input is 1 |
| NAND | ¬(A · B)  | Output is 0 only when both inputs are 1 |
| NOR  | ¬(A + B)  | Output is 0 when at least one input is 1 |
| XOR  | A ⊕ B     | Output is 1 when inputs differ |
| XNOR | ¬(A ⊕ B)  | Output is 1 when inputs match |

## Input Requirements

- Both inputs must contain only binary digits (`0` and `1`)
- Input A and Input B must have the same length
- Any length is supported (the diagram scales automatically)

## Examples

### AND Gate
```
Input A: 11001100
Input B: 10101010
Output:  10001000
```

### XOR Gate
```
Input A: 01001010
Input B: 00110011
Output:  01111001
```

## Technical Details

- Pure HTML/CSS/JavaScript (no dependencies)
- Canvas-based waveform rendering
- Responsive design with brutalist aesthetics
- Monospace fonts: JetBrains Mono & IBM Plex Mono

## Browser Support

Works in all modern browsers that support:
- HTML5 Canvas
- ES6 JavaScript
- CSS Grid

## License

Open source - free to use for educational and commercial purposes.
