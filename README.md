# 🚀 Quantum Computing & Security Research Starter Kit

> **A structured 6-month roadmap with foundational readings, seminal papers, and practical exercises** for aspiring researchers in **quantum computing**, **quantum security**, and **quantum algorithms**.

---

## 📅 1. Six-Month Learning Plan

| Month   | 📌 Focus Area                       | 🎯 Goals                                                                             | 📚 Key Resources                                                                                                                                                                   |
| ------- | ----------------------------------- | ------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1–2** | 🧱 Foundations of Quantum Computing | Master qubit representation, gates, superposition, entanglement, quantum measurement | [Nielsen & Chuang](https://profmcruz.wordpress.com/wp-content/uploads/2017/08/quantum-computation-and-quantum-information-nielsen-chuang.pdf) Ch. 1–4 · [Qiskit Textbook](https://qiskit.org/textbook/) Ch. 1–3                                                                       |
| **3**   | ⚡ Quantum Algorithms                | Understand and implement Deutsch–Jozsa, Grover, Shor, QFT, QPE                       | [Shor (1994)](https://arxiv.org/abs/quant-ph/9508027), [Grover (1996)](https://arxiv.org/abs/quant-ph/9605043) · Qiskit Ch. 4–6                                                    |
| **4**   | 🔐 Quantum Security                 | Study QKD, quantum attacks on RSA/ECC, post-quantum cryptography                     | [BB84 Paper](https://arxiv.org/abs/2003.06557) · [PQC Survey](https://eprint.iacr.org/2008/389.pdf) · [NIST PQC Project](https://csrc.nist.gov/projects/post-quantum-cryptography) |
| **5**   | 💻 Quantum Programming & Simulation | Hands-on with Qiskit, Cirq, PQC libraries                                            | Implement Grover & Shor in Qiskit · Simulate BB84 · Lattice crypto in Python                                                                                                       |
| **6**   | 🧠 Research Integration             | Read latest papers, identify research gap, write a short survey                      | [npj Quantum Information](https://www.nature.com/npjqi/) · [Quantum Journal](https://quantum-journal.org/) · [QCRYPT Proceedings](https://2024.qcrypt.net/)                        |

---

## 📚 2. Curated Reading List

### **Foundational Textbooks**

* 📘 Nielsen & Chuang — *Quantum Computation and Quantum Information* (2000)
* 📗 Rieffel & Polak — *Quantum Computing: A Gentle Introduction*
* 📙 Bernhardt — *Quantum Computing for Everyone*

### **Practical Guides**

* [Qiskit Textbook](https://qiskit.org/textbook/) — IBM’s free interactive guide
* [Quantum Algorithm Zoo](https://quantumalgorithmzoo.org/) — exhaustive algorithm directory
* [NIST Post-Quantum Cryptography Project](https://csrc.nist.gov/projects/post-quantum-cryptography) — PQC standards

---

## 📜 3. Seminal Papers (Chronological)

| Year        | 📝 Paper                                                                              | 🏆 Contribution                                                   |
| ----------- | ------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| **1984**    | [Bennett & Brassard — BB84](https://arxiv.org/abs/2003.06557)                         | First QKD protocol, unconditional security from quantum mechanics |
| **1992**    | Deutsch & Jozsa — *Rapid solution of problems*                                        | First quantum algorithm showing advantage over classical          |
| **1994**    | [Shor — Factoring & Discrete Logs](https://arxiv.org/abs/quant-ph/9508027)            | Polynomial-time factoring, breaks RSA & ECC                       |
| **1996**    | [Grover — Quantum Search](https://arxiv.org/abs/quant-ph/9605043)                     | Quadratic speedup for unstructured search                         |
| **1995–97** | Kitaev — *Quantum Phase Estimation*                                                   | Foundation of many quantum algorithms                             |
| **2009**    | [Bernstein et al. — PQC Survey](https://eprint.iacr.org/2008/389.pdf)                 | Landmark post-quantum cryptography survey                         |
| **2019**    | [Arute et al. — Quantum Supremacy](https://www.nature.com/articles/s41586-019-1666-5) | First experimental claim of quantum computational supremacy       |
| **2022**    | [NIST — PQC Standards](https://csrc.nist.gov/projects/post-quantum-cryptography)      | Kyber & Dilithium chosen as primary PQC algorithms                |

---

## 🛠 4. Practical Tools & Exercises

### **Quantum Programming Frameworks**

* [Qiskit](https://qiskit.org/) (IBM) — quantum circuits & simulation
* [Cirq](https://quantumai.google/cirq) (Google) — NISQ algorithms
* [Ocean](https://docs.ocean.dwavesys.com/) (D-Wave) — quantum annealing
* [Quipper](https://www.mathstat.dal.ca/~selinger/quipper/) — functional quantum programming

### **Beginner Exercises**

1. 🌀 Implement a **Bell state** in Qiskit.
2. 🔍 Create a **Grover’s search** for a 2-qubit oracle.
3. 🔢 Simulate **Shor’s factoring** of 15 into 3×5.
4. 🔑 Build a **BB84 QKD simulation** in Python.

### **Security-Focused Exercises**

1. 📉 Measure Grover’s speedup in **symmetric key cracking**.
2. 🔓 Compare RSA encryption vs. Shor’s factoring time.
3. 🛡 Implement a **lattice-based key exchange** and test against Shor’s simulation.

---

## 🌐 5. Staying Current

* **arXiv:** [quant-ph](https://arxiv.org/list/quant-ph/new), [cs.CR](https://arxiv.org/list/cs.CR/new)
* **Conferences:** [QCRYPT](https://2024.qcrypt.net/), [QIP](https://qipconference.org/), [PQCrypto](https://pqcrypto2025.org/)
* **Journals:** [Quantum](https://quantum-journal.org/), [npj Quantum Information](https://www.nature.com/npjqi/), [IEEE TQE](https://ieeexplore.ieee.org/xpl/RecentIssue.jsp?punumber=8931614)

---

💡 *Tip:* Keep a research log where you summarise every paper you read in **100 words or less** — it will help you quickly recall and connect ideas.
