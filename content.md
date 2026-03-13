---
marp: true
theme: uncover
paginate: true
backgroundColor: #fff
header: 'Deep Learning for B5G O-RAN'
footer: 'TAICA_AIASE2026_112368086'
style: |

  h1 { font-size: 44px; }
  h2 { font-size: 30px; }

  p, li { font-size: 25px; }

  /* 自訂 class，可用於單張覆寫 */
  .big-title { font-size: 56px; }

---

# **Deep Learning for B5G Open Radio Access Network**
## Evolution, Survey, Case Studies, and Challenges

- **Authors**: Bouziane Brik, Karim Boutiba, and Adlen Ksentini
- **Source**: IEEE Open Journal of the Communications Society, 2022

---

## **Agenda**

- **I. Evolution of RAN Architectures**
  - From D-RAN to the O-RAN Paradigm
- **II. Deep Learning Applications in O-RAN**
  - Resource, Mobility, and Spectrum Management
- **III. Case Studies on DL Deployment**
  - Federated Learning & Reinforcement Learning
- **IV. MLOps and Automation**
  - Building Sustainable AI Models in RAN
- **V. Challenges & Future Directions**
- **VI. Conclusion**

---

## **I. Introduction: B5G/6G & O-RAN**

- **B5G/6G Vision**:
  - Shift from IoT to "Connected Intelligence".
  - Unparalleled use cases: XR, autonomous systems, telemedicine.
  - Requires ultra-low latency, high data rates, and energy efficiency.
- **Limitations of Traditional RAN**:
  - Closed, proprietary, and hardware-coupled.
  - Lacks flexibility for diverse B5G services.
- **The O-RAN Paradigm**:
  - **Core Concepts**: Open, software-driven, virtualized, and intelligent.
  - Heavy reliance on Machine Learning (ML/DL) to fulfill QoS.

---

## **Evolution of RAN: D-RAN (3G/4G)**

- **Distributed RAN (D-RAN)**:
  - Separation of signal and radio processing units.
  - **BBU (Baseband Unit)**: Handles baseband signal processing.
  - **RRH (Remote Radio Head)**: Handles radio functions (modulation, amplification).
  - Connected via **Fronthaul** (e.g., optical fiber).

---

## **Evolution of RAN: C-RAN**

- **Cloudified RAN (C-RAN)**:
  - Centralization and cloudification of the BBU pool.
  - Multiple RRHs connect to a shared BBU pool via fronthaul.
  - **Benefits**:
    - Decreased energy consumption.
    - Improved scalability and spectral efficiency.
    - Facilitates load balancing.

---

## **Evolution of RAN: vRAN**

- **Virtualized RAN (vRAN)**:
  - Leverages **NFV** (Network Function Virtualization) and **SDN** (Software Defined Network).
  - Decouples control and data planes.
  - Virtualized BBUs (vBBUs) deployed on standard server hardware (DU Cloud).
  - **Benefits**: Dynamic capacity scaling, lower CAPEX/OPEX.

---

## **The O-RAN Architecture**

- **Disaggregation & Open Interfaces**: Avoids vendor lock-in.
- **Key Components**:
  - **Non-RT RIC**: >1s control loop, trains AI/ML models (rApps).
  - **Near-RT RIC**: 10ms-1s control loop, executes AI/ML models (xApps).
  - **O-CU (Central Unit)**: RRC, PDCP protocols.
  - **O-DU (Distributed Unit)**: RLC, MAC, High-PHY.
  - **O-RU (Radio Unit)**: Low-PHY, RF processing.


---

## **RAN Architecture Comparison**
*(Summary of Table 2)*

| Feature | C-RAN | vRAN | O-RAN |
| :--- | :--- | :--- | :--- |
| **Edge Support** | Centralized | Yes (MEC) | Yes (MEC) |
| **Virtualization** | No | Yes | Yes |
| **Multi-vendor** | No | Yes | Yes |
| **AI Support** | Medium | Medium | **High (RIC)** |
| **Open Interfaces**| No | No | **Yes** |
| **Latency** | High | Low | Low |

- **Conclusion**: O-RAN uniquely combines open interfaces, high AI support, and multi-vendor interoperability.

---

## **Functional Split Options in O-RAN**

- **Motivation**: Balance fronthaul bandwidth/latency vs. centralization benefits.
- **3GPP Split Options**: 8 defined options for 4G/5G.
- **O-RAN Focus**:
  - **High-layer split (Option 2)**: F1 Interface (between CU and DU).
  - **Low-layer split (Option 7.2x)**: Open Fronthaul (between DU and RU).

---

## **II. DL Applications in O-RAN: Overview**

- **AI/ML Integration**: Models are deployed as **xApps** (Near-RT RIC) or **rApps** (Non-RT RIC).
- **Three Main Optimization Categories**:
  1. **Resource Management**: Scheduling, power allocation.
  2. **Mobility Management**: Handover prediction, BS energy saving.
  3. **Spectrum Management**: Channel estimation, beam selection.
- **Goal**: Fulfill stringent 5G/B5G QoS requirements dynamically.

---

## **App 1: Resource Management (Problem)**

- **Challenges in RRM (Radio Resource Management)**:
  - Dynamic changes in radio access and service requirements.
  - **Radio Resource Allocation**: Assigning PRBs to meet latency/throughput.
  - **Resource Scheduling**: Mitigating inter/intra-cell interference.
  - **Power Allocation**: Maximizing downlink sum-rate under constraints.
- **Traditional limitations**: Heuristic algorithms lack adaptability in dense 5G networks.

---

## **App 1: Resource Management (Solutions)**
*(Summary of Table 3)*

- **Traffic Prediction**: 
  - **LSTM / Deep Tree**: Predict future traffic to adjust UL/DL ratios.
- **Dynamic Scheduling**:
  - **Reinforcement Learning (RL / DRL)**: Online scheduling to tackle small time-scale network dynamics.
- **Power Allocation**:
  - **Deep Q-Network (DQN) / DDPG**: Maximize cell sum-rate and optimize Massive MIMO power allocation.
  - **Loss Function**:
  $ L = \left( r + \lambda \max_{a'} Q'(s', a', \theta') - Q(s, a, \theta) \right)^2 $

---

## **App 1: Resource Management (O-RAN Integration)**

- **Target Modules**: **O-DU** (MAC and High-PHY layers).
- **Workflow**:
  - **O1 Interface**: Monitors UE data and traffic patterns.
  - **Near-RT RIC**: Executes DRL-based xApps for resource assignment (NR-MAC) and scheduling (NR-Scheduler).
  - **E2 Interface**: Enforces scheduling policies and power configurations to the O-DU.

---

## **App 2: Mobility Management (Problem)**

- **Challenges in Mobility**:
  - **Handover (HO) Management**: mmWave is vulnerable to blockages; sudden signal drops cause HO failures or ping-pong effects.
  - **Base Station Energy**: BS densification in 5G drastically increases energy consumption.
- **Objective**: Minimize HO cost (latency, overhead) and optimize BS sleep modes without compromising QoS.

---

## **App 2: Mobility Management (Solutions)**
*(Summary of Table 4)*

- **Handover Optimization**:
  - **DNN / LSTM**: Learn UE historical trajectories to predict the next best BS, enabling early HO preparation.
- **Energy Saving (BS Sleep Modes)**:
  - **Actor-Critic RL / Q-Learning**: Dynamically activate/deactivate small cells based on real-time traffic demand.

---

## **App 2: Mobility Management (O-RAN Integration)**

- **Target Modules**: **O-CU-CP** (RRC layer).
- **Workflow**:
  - **Function**: UE and gNB procedure management.
  - **Near-RT RIC**: Hosts mobility management xApps.
  - **Execution**: Predicts UE mobility and sends HO commands or BS sleep mode triggers via the **E2 interface** to the O-CU-CP.

---

## **App 3: Spectrum Management (Problem)**

- **Challenges in Spectrum Efficiency**:
  - **Massive MIMO**: High computational complexity for optimal signal detection and accurate Channel State Information (CSI) estimation.
  - **mmWave Communications**: Requires precise beam selection and alignment due to high path loss and blockages.
  - **Signal Processing**: Complex encoding, decoding, and modulation classification.

---

## **App 3: Spectrum Management (Solutions)**
*(Summary of Table 5)*

- **Channel Estimation**:
  - **DNN**: Reconstructs CSI accurately with lower computational complexity than traditional methods.
- **Beam Selection**:
  - **RL / Contextual Bandits**: Autonomously learns blockage patterns to select the optimal mmWave beam.
- **Signal Classification**:
  - **CNN / LSTM**: Automatic Modulation Classification (AMC) under varying SNR conditions.

---

## **App 3: Spectrum Management (O-RAN Integration)**

- **Target Modules**: **O-DU** (High-PHY) and **O-RU** (Low-PHY).
- **Workflow**:
  - **O-DU (PUCCH/PDSCH)**: Handles DNN-based channel estimation and signal decoding.
  - **O-RU**: Executes RL-based beam selection at the Low-PHY layer.
  - **RIC Coordination**: Non-RT RIC trains models offline; Near-RT RIC applies inference via A1/E2 interfaces.

---

## **III. Case Study I: Federated Learning (FL)**

- **Why FL in O-RAN?** Preserves multi-operator privacy and reduces fronthaul/midhaul data overhead.
- **Deployment Workflow**:
  1. **Local Training**: O-RUs train local models using cell-specific data.
  2. **Aggregation**: Local weights are sent to **Non-RT RIC** via **O1 interface** to build a global model.
  3. **Deployment**: Global model is deployed as an xApp in **Near-RT RIC**.
  4. **Execution**: Near-RT RIC enforces decisions on O-DU/O-CU via **E2 interface**.

---

## **III. Case Study II: Reinforcement Learning**

- **Why RL in O-RAN?** Enables real-time, trial-and-error optimization (e.g., DQN for scheduling).
- **MDP Formulation**: State (network load), Action (PRB allocation), Reward (QoS fulfillment).
- **Deployment Workflow**:
  - **Agent Location**: Deployed as an xApp in **Near-RT RIC**.
  - **Interaction**: Agent takes actions via **E2 interface** to O-DU/O-CU.
  - **Feedback**: Receives new states and rewards via **O1 interface**.

---

## **IV. MLOps and Automation in O-RAN**

- **The Problem**: ML model performance degrades over time due to dynamic radio environments (Data Skew/Drift).
- **Level 1: Manual MLOps**: Manual data extraction, training, and deployment (Not scalable).
- **Level 2: Automated MLOps**:
  - **Continuous Training (CT)**: Auto-retraining triggered by performance drops.
  - **Continuous Delivery (CD)**: Auto-deployment of updated models.
  - **Metadata Store**: Tracks pipeline execution for debugging.

---

## **V. Challenges & Future Directions**

- **Security Concerns**: Open interfaces (E2, O1, Fronthaul) increase the attack surface (e.g., Man-in-the-Middle).
- **Network Slicing Integration**: Ensuring strict SLA isolation across shared O-RAN components.
- **MEC & SON Integration**: Harmonizing ETSI MEC and 3GPP SON with O-RAN's RIC architecture.
- **Algorithm Convergence**: Ensuring distributed multi-agent RL converges quickly without network instability.

---

# **Conclusion**

- O-RAN represents a paradigm shift towards an open, disaggregated, and intelligent RAN.
- Deep Learning is the key enabler for optimizing Resource, Mobility, and Spectrum management.
- Implementing MLOps is critical for maintaining AI model reliability in dynamic B5G/6G environments.

---

# **Q & A**
## Thank you for your attention!