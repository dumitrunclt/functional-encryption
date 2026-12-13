#  Multi-Party Functional Encryption (MPFE)

A curated list of open-source libraries, software implementations, frameworks, and foundational papers for Multi-Party Functional Encryption (MPFE), including references to more specific notions such as Multi-Input Functional Encryption (MIFE) and Decentralized Multi-Client FE (DMCFE), but also (to some extent) well-known Identity-Based Encryption (IBE) and Attribute-Based Encryption (ABE).

Functional Encryption (FE) generalizes public-key cryptography by allowing private key holders to evaluate specific functions over encrypted data without decrypting the full plaintext. Multi-Party Functional Encryption (MPFE) extend this to decentralized ciphertexts and keys, enabling computation over ciphertexts and keys originating from distributed sources.

**Note:** This repository is intended to support the paper [**Multi-Party Functional Encryption (MPFE): A tool in the distributed and decentralized world**](https://eprint.iacr.org/2025/1902.pdf) and maintain an up to date list of MPFE implementations (ongoing)

## Contents
- [Libraries](#libraries)
    - [Dedicated FE and MIFE Libraries](#dedicated-fe-and-mife-libraries)
    - [Attribute-Based & Identity-Based Libraries](#attribute-based-abe--identity-based-ibe-libraries)
    - [Lightweight & IoT-Focused Libraries](#lightweight--iot-focused-libraries)
    - [Hardware-Assisted & Specialized Implementations Libraries](#hardware-assisted--specialized-implementations-libraries)
    - [General Cryptographic & Math Libraries](#general-cryptographic--math-libraries)
    - [Other Libraries](#other-libraries)
- [Foundational Papers for Implementations & Paper Artifacts](#foundational-papers-for-implementations--paper-artifacts)
    - [Attribute-Based & Identity-Based](#attribute-based-abe--identity-based-ibe)
    - [Applications of MPFE](#applications-of-mpfe)
    - [Hardware-Assisted & Specialized Implementations](#hardware-assisted--specialized-implementations)
    - [Others](#others)
- [Related Awesome Lists](#related-awesome-lists)


## Libraries

Comprehensive collection of software implementations, libraries, and frameworks supporting Functional Encryption paradigms.

### Dedicated FE and MIFE Libraries

Libraries specifically designed to implement core Functional Encryption (FE), Multi-Input Functional Encryption (MIFE), and Decentralized Multi-Client Functional Encryption (DMCFE) schemes.

- [**PyFE4AI**](https://github.com/spire-studio/pyfe4ai) (`Python`) - Python library for (MP)FE for trustworthy AI, including implementations for standard FE, MIFE, MCFE, DMCFE.
- [**dmcfe**](https://github.com/Cosmian/dmcfe) (`Rust` / `C`) - Implementation of Decentralized Multi-Client Functional Encryption (DMCFE) and Multi-Client Functional Encryption (MCFE) over the BLS12-381 elliptic curve.
- [**GoFE**](https://github.com/fentec-project/gofe) (`Go`) - Developed by the EU FENTEC project. Implements Inner-Product FE (IPFE) and Quadratic FE schemes.
  - [gofe-wasm] - WebAssembly bindings to execute GoFE functions in JavaScript/browser environments.
  - [abe-wrappers] - Language wrappers for integrating GoFE into other programming environments.
- [**CiFEr**](https://github.com/fentec-project/CiFEr) (`C`) - Developed by the FENTEC project. A C library for Inner-Product Functional Encryption schemes.
- [**PyMIFE**](https://github.com/MechFroG88/PyMIFE) (`Python`) - Python library dedicated to Multi-Input Functional Encryption (MIFE) prototyping and experimental evaluation.
- [**PyFE**](https://github.com/OpenMined/PyFE) (`Python`) - OpenMined library implementing Functional Encryption schemes in Python.
- [**FHIPE**](https://github.com/kevinlewi/fhipe) (`C` / `Python`) - Implementation of Function-Hiding Inner Product Encryption (FHIPE) by Kevin Lewi.
- [**OpenFHE**](https://github.com/openfheorg/openfhe-development) (`C++`) – Open-source lattice cryptography framework that includes implementations for lattice-based Inner-Product Functional Encryption (IPFE) schemes.
- [**LibPFE**](https://github.com/WeiqiNs/LibPFE)  (`C` / `C++`) / [**GoPFE**](https://github.com/WeiqiNs/GoPFE) (`Go`) / [**RustPFE**](https://github.com/WeiqiNs/RustPFE) (`Rust`) - Pairing-based functional encryption library implementing eight function-hiding inner-product and quadratic FE schemes. See also CudaPFE lower.

### Attribute-Based (ABE) & Identity-Based (IBE) Libraries

Libraries and software frameworks dedicated to implementing Attribute-Based Encryption (CP-ABE, KP-ABE) and Identity-Based Encryption (IBE) schemes. (Note: ABE and IBE are a particular form of FE)

- [**OpenABE**](https://github.com/zeutro/OpenABE) (`C` / `C++`) - Developed by Zeutro. A suite for Attribute-Based Encryption (CP-ABE, KP-ABE) and Identity-Based Encryption.
- [**Rabe**](https://github.com/Fraunhofer-AISEC/Rabe) (`Rust`) - Developed by Fraunhofer AISEC. A memory-safe Rust library for Attribute-Based Encryption.
- [**Charm-Crypto**](https://github.com/JHUISI/charm) (`Python`) - Developed by JHU Security and Crypto Lab. Framework for rapid prototyping of advanced cryptosystems including ABE, IBE, and commitment schemes.
- [**MA-ABE**](https://github.com/nguzinski/MABE_working) (`C++`) - Poof-of-concept for Multi-Authority ABE (MA-ABE).



### Lightweight & IoT-Focused Libraries

Software implementations specifically optimized to deploy Functional Encryption on resource-constrained devices, embedded systems, and ARM Cortex microcontrollers.

- **sumFE / sumFE v2** (`C` / `Embedded`) - Lightweight Functional Encryption implementation optimized for IoT and resource-constrained microcontrollers.
  

### Hardware-Assisted & Specialized Implementations Libraries

Frameworks leveraging specialized secure hardware accelerators or hardware enclaves to evaluate arbitrary functions over encrypted data.

- **Iron** (`C` / `C++`) - Functional Encryption using Intel SGX hardware enclaves to support arbitrary functions efficiently via isolated execution.
- [**Enclaved-FE**](https://github.com/cryptohackathon/enclaved-FE) - Framework (C++) enabling applications using FENTEC Functional Encryption libraries (CiFEr, GoFE) to run inside Intel SGX secure enclaves.
- [**CiFEr-GPU**](https://github.com/Artemisl/CiFEr-GPU) - GPU-accelerated functional encryption library (C/CUDA) extending CiFEr with CUDA Baby-Step Giant-Step (BSGS) discrete logarithm solving and MNIST benchmarks.
- [**CudaPFE**](https://github.com/WeiqiNs/CudaPFE) - Pairing-based functional encryption in CUDA/C++ implementing batched function-hiding inner-product and quadratic FE schemes on NVIDIA GPUs. See also LibPFE/GoPFE/RustPFE upper.


### General Cryptographic & Math Libraries

Underlying mathematical and pairing libraries that do not implement FE natively but are frequently used as the algebraic foundations for constructing FE, IBE, and ABE schemes.

- [**FLINT (Fast Library for Number Theory)**](https://flintlib.org/) (`C`) 
  - **Description:** Highly optimized C library for number theory, providing efficient algorithms for polynomial arithmetic, matrix operations, finite field arithmetic, and multiprecision integer computations.
- [**PBC (Pairing-Based Cryptography)**](https://crypto.stanford.edu/pbc/) (`C`)
  - **Description:** C library built on top of GMP that provides abstract mathematical operations for bilinear pairings over elliptic curves, forming the core algebraic primitive required for pairing-based FE, IBE, and ABE schemes.
- [**arkworks (ark-algebra)**](https://github.com/arkworks-rs/algebra) (`Rust`)
   - **Description:** Memory-safe Rust ecosystem providing pairing-friendly elliptic curves (e.g., BLS12-381, BN254) that power modern Rust FE libraries like `dmcfe`.
- [**mcl**](https://github.com/herumi/mcl) (`C` / `C++`) – High-performance pairing library for BLS12-381 and BN254 curves, frequently used as a fast backend for pairing-based functional keys.
- [**RELIC**](https://github.com/relic-toolkit/relic) (`C` / `C++`) – A flexible, high-performance cryptographic toolkit supporting pairing-friendly curves, elliptic curve cryptography, and finite field arithmetic across server and embedded architectures.

### Other Libraries
- [**IPFE Browser Extension**](https://github.com/systemslibrarian/crypto-lab-function-key) - Function Key. IPFE in [browser](https://systemslibrarian.github.io/crypto-lab-function-key/)

Other implementations:
- [**DistribitedIBE**](https://github.com/Fairblock/DistributedIBE) (`Go`) - Threshold IBE implementation.
  

## Foundational Papers for Implementations & Paper Artifacts

Academic research papers and technical specifications that explicitly introduce, underpin, or evaluate the specific software libraries and implementations listed in this repository.

- **Multi-party Functional Encryption (MPFE)** Agrawal, S., Goyal, R., & Tomida, J. (2021, November). Multi-party functional encryption. In Theory of Cryptography Conference (pp. 224-255). Cham: Springer International Publishing. [ePrint 2020/1266](https://eprint.iacr.org/2020/1266.pdf)
- **Decentralized Multi-Client Functional Encryption (DMCFE)** 
  - Chotard et al., *"Decentralized Multi-Client Functional Encryption for Inner Product"*, ASIACRYPT 2018\. [ePrint 2018/699](https://eprint.iacr.org/2018/699) — *Underlies the Cosmian DMCFE implementation.*
- **Inner-Product Functional Encryption Foundations**
  - Abdalla et al., *"Simple Functional Encryption Schemes for Inner Products"*, CRYPTO 2015\. [ePrint 2015/017](https://eprint.iacr.org/2015/017) — *Foundational paper for IPFE implemented across GoFE, CiFEr, and DMCFE.*
- **Lightweight FE for IoT (sumFE)**
  - Frimpong et al., *"Need for Speed: Leveraging the Power of Functional Encryption for Resource-Constrained Devices"*, IoTBD 2024\. — *Underlies the sumFE library.*
- **GoFE &amp; FENTEC Framework**
  - FENTEC Consortium, *"Functional ENcryption TEChnologies (FENTEC)"*, EU H2020 Project. [fentec.eu](https://fentec.eu/) — *Underlies GoFE and CiFEr.*



 ### Attribute-Based (ABE) & Identity-Based (IBE)
 
-  [**CP-ABE**](https://github.com/RajWorking/CP-ABE) (`Python`) - Paper artifact. Bagchi, P., Bera, B., Maheshwari, R., Das, A. K., Yau, D. K., & Sikdar, B. (2023, May). An efficient and secure post-quantum multi-authority ciphertext-policy attribute-based encryption method using lattice. In IEEE INFOCOM 2023-IEEE Conference on Computer Communications Workshops (INFOCOM WKSHPS) (pp. 1-6). IEEE. [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10225757)
-  [**HIBP-IPFE**](https://github.com/chengyi-chris/HIBP-IPFE) (`Python`) - Paper artifact. Lee, C. Y., Liu, Z. Y., Mambo, M., & Tso, R. (2024). Privacy‐Enhanced Data Sharing Systems from Hierarchical ID‐Based Puncturable Functional Encryption with Inner Product Predicates. IET Information Security, 2024(1), 5535196 [Paper](https://ietresearch.onlinelibrary.wiley.com/doi/pdf/10.1049/2024/5535196)
-  **MA-ABE for Mobile Cloud Computing (MCC)** Koe et al., *"Decentralized and Lightweight Server-Aided Revocable Attribute-Based Encryption for Mobile Cloud Computing"*, IEEE Transactions on Dependable and Secure Computing, 2026. [IEEE TDSC](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11535106) - Paper artifact: [Decentralized-Revocable-ABE-MCC](https://github.com/arthursandorvk/Decentralized-Revocable-ABE-MCC)


### Applications of MPFE

Machine Learning:

- **FE Libraries for Machine Learning &amp; Survey** Panzade et al., *"Privacy-Preserving Machine Learning Using Functional Encryption: Opportunities and Challenges"*, IEEE Internet of Things Journal, 2023\. — *Analyzes performance and utility of FLINT, PBC, GoFE, and PyFE for PPML.*
- [**EncCluster**](https://github.com/SamaneMohammadi/EncCluster)(`Python`) - EncCluster uses DMCFE for Federated Learning (FL). Artifact for Tsouvalas, V., Mohammadi, S., Balador, A., Ozcelebi, T., Flammini, F., & Meratnia, N. (2025). EncCluster: Scalable functional encryption in federated learning through weight clustering and probabilistic filters. Pervasive and Mobile Computing, 108, 102021. [Paper](https://www.sciencedirect.com/science/article/pii/S1574119225000100) See also [**EncCluster**](https://github.com/Nousphera/EncCluster)
- [**FLAD-MIFE**](https://github.com/aleph-fbk/flad-mife) (`Python`) - FLAD (Federated Learning approach to DDoS Attack Detection) is an adaptive Federated Learning (FL) using MIFE, proposed in the research paper: Sorbera, E., Zanetti, F., Brandi, G., Tomasi, A., Doriguzzi-Corin, R., & Ranise, S. (2025, November). Adaptive Federated Learning with Functional Encryption: A Comparison of Classical and Quantum-safe Options. In 2025 3rd International Conference on Foundation and Large Language Models (FLLM) (pp. 1188-1195). IEEE. [Paper](https://ieeexplore.ieee.org/document/11391241/)
- [**EFU**](https://github.com/SamaneMohammadi/EFU) (`Python`) - Enforced Federated Unlearning via Functional Encryption. Artifact for Mohammadi, S., Tsouvalas, V., Symeonidis, I., Balador, A., Ozcelebi, T., Flammini, F., & Meratnia, N. (2025, November). Efu: Enforcing federated unlearning via functional encryption. In Proceedings of the 34th ACM International Conference on Information and Knowledge Management (pp. 2148-2158). [Paper](https://dl.acm.org/doi/10.1145/3746252.3761091). See also [**EFU**](https://github.com/Nousphera/EFU)


### Hardware-Assisted & Specialized Implementations
- [**FENTEC** Acceleration of FE-QF with Xilinx Zynq MPSoC]() - Hardware accelerator for Functional Encryption for Quadratic Functions (FE-QF) scheme introduced in the research paper: Bahadori, M., Järvinen, K., Marc, T., & Stopar, M. (2021). Speed reading in the dark: Accelerating functional encryption for quadratic functions with reprogrammable hardware. IACR Transactions on Cryptographic Hardware and Embedded Systems, 1-27. [Paper](https://tches.iacr.org/index.php/TCHES/article/view/8966/8544) 
- **Intel SGX Hardware-Assisted FE (Iron)** Fisch et al., *"Iron: Functional Encryption using Intel SGX"*, ACM CCS 2017\. [Paper](https://dl.acm.org/doi/10.1145/3133956.3134106) — *Underlies the Iron enclave framework.*
- **Hardware accelerator** Bahadori et al., *"Speed reading in the dark: Accelerating functional encryption for quadratic functions with reprogrammable hardware"*, CHES 2021\. — *Hardware accelerator for Functional Encryption for Quadratic Functions (FE-QF) scheme.*
- [**cuFE**](https://github.com/hkh112/cuFE) (`Terra`, `Cuda`, `C`, `C++`) - High-performance GPU implementation (CUDA/C/C++) of Ring-LWE Inner-Product Functional Encryption (IPFE) with applications to privacy-preserving Support Vector Machines (SVM). Han, K. H., Lee, W. K., Karmakar, A., Mera, J. M. B., & Hwang, S. O. (2023). cuFE: High performance privacy preserving support vector machine with inner-product functional encryption. IEEE Transactions on Emerging Topics in Computing, 12(1), 328-343. [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10089390)

### Others
- [**SPADE**](https://github.com/hosseinabdinf/SPADE) (`Go`) - Enables selective and partial decryption queries over encrypted vectors. Nuoskala, C., Abdinasibfar, H., & Michalas, A. (2024, October). Spade: Digging into selective and partial decryption using functional encryption. In International Conference on Security and Privacy in Communication Systems (pp. 34-58). Cham: Springer Nature Switzerland. [ePrint 1387/2024](https://eprint.iacr.org/2024/1387)).
  
## Related Awesome Lists

Curated repositories and community collections focusing on adjacent privacy-preserving cryptographic primitives and multi-party computation paradigms:

* [**awesome-mpc**](https://github.com/rdragos/awesome-mpc) \- Curated list of Multi-Party Computation (MPC) frameworks and libraries.
* [**awesome-zama**](https://github.com/zama-ai/awesome-zama) \- Resources and tools for Fully Homomorphic Encryption (FHE).
* [**awesome-cryptography**](https://github.com/sobolevn/awesome-cryptography) \- Comprehensive collection of cryptography tools, code, and resources.

## Acknowledgements

This list was developed as part of the [PATTERN](https://chistera-pattern.github.io/) research project.

This work was supported by a grant of the Ministry of Research, Innovation and Digitalization, CNCS/CCCDI - UEFISCDI, project number ERANET-CHISTERA-IV-PATTERN, within PNCDI IV. [PATTERN (UB)](https://sites.google.com/unibuc.ro/patternub/) 


