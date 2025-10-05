# Quantum Battleship: A Grover's Search Implementation

**Team Name:** [Maybe-Heisenberg]

---

## Our Team

* **Member 1:** [Shiva], [venkatashivasai07@gmail.com]
* **Member 2:** [Abhijeet], [abhijeetlella@gmail.com]

"What we observe is not nature itself, but nature exposed to our method of questioning."
— Werner Heisenberg

## Our Solution

### Abstract

This project presents a quantum solution to the classic Battleship game using **Grover's Search Algorithm**. While a classical brute-force approach requires checking squares one-by-one, our quantum algorithm places all 16 board positions into a superposition and finds all 5 hidden ship segments in a single quantum query. This demonstrates the quadratic speedup promised by quantum search. The algorithm was implemented in Qiskit and validated on the `AerSimulator`, with results clearly showing the successful amplification of the target states.

### Methodology and Reasoning

The hackathon prompt suggested using the Elitzur-Vaidman bomb tester for an "interaction-free" measurement approach. While this is a fascinating application of quantum mechanics, we chose to implement **Grover's Search Algorithm** for the following reasons:

1.  **Canonical for Search:** Grover's algorithm is the quintessential quantum algorithm designed specifically for unstructured search problems, which is a perfect fit for finding hidden items on a grid.
2.  **Demonstrates Amplitude Amplification:** This approach allowed us to showcase the powerful concept of amplitude amplification, a core principle in quantum computing.
3.  **Clear Speedup:** The algorithm has a mathematically proven quadratic speedup over classical search, which we successfully demonstrated.

Our implementation uses **4 qubits** to represent the search space, as $2^4 = 16$. This `log2(N)` approach is the correct and most efficient way to structure the search, allowing the 4 qubits to represent the "address" of any square on the board.

### Code Implementation

The full, commented code is available in the Jupyter Notebook: [`Quantum_Battleship_Grover.ipynb`](./Quantum_Battleship_Solver.ipynb).

The core of the algorithm is the **Oracle**, which recognizes and "marks" the states corresponding to ship locations using phase kickback. A key snippet is shown below:

```python
def create_oracle(index_qubits, ancilla, ship_indices):
    """
    Creates the oracle that marks ship states using phase kickback.
    It flips the ancilla qubit if the index_qubits match a ship location.
    """
    num_index_qubits = len(index_qubits)
    oracle_circuit = QuantumCircuit(index_qubits, ancilla, name="Oracle")
    
    for ship in ship_indices:
        # Get binary representation of the ship's index
        binary_ship = format(ship, f'0{num_index_qubits}b')
        
        # Apply X gates to flip controls for '0' bits
        for i, bit in enumerate(binary_ship):
            if bit == '0':
                oracle_circuit.x(index_qubits[i])
        
        # Apply multi-controlled X gate
        oracle_circuit.mcx(index_qubits, ancilla)
        
        # Uncompute the X gates
        for i, bit in enumerate(binary_ship):
            if bit == '0':
                oracle_circuit.x(index_qubits[i])


Results, Outputs, and Visualizations
The algorithm was executed on the Qiskit AerSimulator with 2048 shots. The results overwhelmingly identified the correct ship locations.

Final Measurement Counts:

Deduced Probability Heatmap:
(Note: Make sure your heatmap image is saved in a results/ folder with this name, or update the link!)

Final Board Deduction: The algorithm successfully reconstructed the hidden board from the measurement results.

--- HIDDEN BOARD ---
   0  1  2  3 
  ------------
0 | .  .  .  . 
1 | X  .  .  . 
2 | X  .  .  . 
3 | X  X  X  . 

--- DEDUCED BOARD (NOW IT WORKS!) ---
   0  1  2  3 
  ------------
0 | .  .  .  . 
1 | X  .  .  . 
2 | X  .  .  . 
3 | X  X  X  . 
Challenges Faced and How We Solved Them
This project involved a significant debugging and refactoring journey, which was a key part of our learning process.

Challenge 1: Flawed N-Qubit Approach: Our first attempt involved using one qubit for each of the 16 squares. We discovered this was fundamentally incorrect, as a superposition over 16 qubits creates a massive 2 
16
  state space. The probability of the desired states was too diluted for the search to work, resulting in random noise.

Challenge 2: The log2(N) Refactor: The breakthrough came when we reframed the problem. We refactored the entire algorithm to use just 4 qubits (log2(16)) to represent the address of each square. This correctly constrained the search space to the 16 items of interest and allowed the amplitude amplification to function as expected.

Challenge 3: Classical Processing Bug: We also debugged a subtle IndexError in our classical post-processing code, correcting how measurement bitstrings from Qiskit were parsed into board indices.

Hackathon Score
Our solution found all 5 ship segments with 1 quantum query (iteration).

Grover Efficiency Score: 1.0000

Query Ratio (Grover/Brute-force): 0.0625 (1 quantum query vs. 16 classical queries)

Final Battleship Score: 0.9375
