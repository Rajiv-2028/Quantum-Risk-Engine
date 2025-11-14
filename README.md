# Quantum-Risk-Engine
# 🏆 Team Quarkitects: The Quantum Risk Engine 🏆
**Qiskit Fall Fest — Beyond Bits Hackathon (Nov 2025)**

---

### Project Pitch: Beyond Price... to Risk

This project moves "Beyond Bits" by moving beyond the simple academic problem of **Price**.

Most quantum finance projects just calculate a price. This is a toy problem. Professional traders and banks don't just care about price; they care about **managing risk**.

Our project builds a professional-grade tool to calculate the two most important risk metrics:
1.  **Delta ($\Delta$)**: The first-order, immediate risk exposure.
2.  **Gamma ($\Gamma$)**: The second-order, "risk of the risk" that measures stability.

---

### Our Solution & "Aha!" Moment (Quantum Relevance)

We built a high-fidelity "Quantum Risk Engine" using Qiskit's `FasterAmplitudeEstimation` (FAE) algorithm.

Our key discovery was that a 5-qubit model (32 points) is fast but gives a **completely wrong** answer. We pushed our model to **7-qubits** (128 points) to achieve a high-fidelity, *accurate* simulation.

This plot proves why our 7-qubit model was necessary:

![5-qubit vs 7-qubit Model Accuracy](accuracy_plot.png)

* **Left (5-Qubit):** A "blocky," low-fidelity model that gives inaccurate results.
* **Right (7-Qubit):** A smooth, high-fidelity model that accurately represents the price distribution.

---

### The Demo: Our Final Dashboard (Feasibility)

We run our 7-qubit simulation three times (S, S+1, S-1) to get our price and risk data. This is a complex process that takes **~45 minutes** to run.

Here is the final, saved output from our notebook, proving our model's accuracy. Our quantum results (left) are a near-perfect match for the classical validation (right):

![Quantum Risk Dashboard Output](dashboard.png)

---

### The "Mic-Drop" Validation (Innovation & Feasibility)

This is our final proof.

We plotted the true, classical curves for Price, Delta, and Gamma. As you can see, our **quantum-calculated results (the red dots)** land **perfectly** on the correct curves.

This validates that our model is not a toy—it correctly solves for these complex, second-order risk metrics.

![Risk Landscape Validation Plot](landscape_plot.png)

---

### 📂 Repository Contents

1.  **[Quantum_Risk_Engine.ipynb](Quantum_Risk_Engine.ipynb):** The complete Colab notebook with all saved **7-qubit outputs** and plots.
2.  **[Project_Pitch.pdf](Project_Pitch.pdf):** Our 5-slide summary pitch deck (for a potential Top 5 presentation).
3.  **Images (`.png`):** The screenshots embedded above.

---

### 🧑‍💻 The Team
Quarkitects
