# RTS-OF-HDLC-PROTOCOLS

# HDLC PROTOCOL (High-Level Data Link Control)

## – DETAILED REPORT

### 1. Introduction

HDLC (High-Level Data Link Control) is a bit-oriented synchronous Data Link Layer protocol developed by the International Organization for Standardization (ISO).

It is widely used in:

* Computer networks
* WAN communication
* Point-to-point communication
* Satellite communication

HDLC provides:

* Reliable data transfer
* Error detection
* Flow control
* Efficient communication between devices

In communication systems, problems such as:

* Noise
* Frame corruption
* Data loss
* Synchronization issues
  can occur.

HDLC ensures:
✅ Reliable frame transmission
✅ Proper synchronization
✅ Error-free communication
✅ Efficient bandwidth utilization

---

# 2. Need for HDLC Protocol

Earlier communication methods had several drawbacks:

## Character-Oriented Protocols

* Used character encoding
* Difficult to support binary data
* Lower efficiency

## Simple Transmission Methods

* No proper error handling
* Poor synchronization
* Limited reliability

### Solution → HDLC

HDLC was introduced to:

* Support high-speed communication
* Provide reliable frame delivery
* Handle errors efficiently
* Support full-duplex communication

---

# 3. Key Characteristics of HDLC

## 1. Bit-Oriented Protocol

HDLC treats data as a stream of bits instead of characters.

## 2. Synchronous Communication

Sender and receiver operate using synchronized clocks.

## 3. Error Detection

Uses CRC (Cyclic Redundancy Check) for detecting errors.

## 4. Flow Control

Controls transmission speed between sender and receiver.

## 5. Full Duplex Communication

Allows simultaneous two-way communication.

## 6. Frame-Based Transmission

Data is transmitted in the form of frames.

---

# 4. HDLC Frame Structure

An HDLC frame consists of:

| Field   | Size       | Function                     |
| ------- | ---------- | ---------------------------- |
| Flag    | 8 bits     | Marks beginning/end of frame |
| Address | 8 bits     | Destination address          |
| Control | 8/16 bits  | Flow & error control         |
| Data    | Variable   | Actual information           |
| FCS     | 16/32 bits | Error checking               |
| Flag    | 8 bits     | End of frame                 |

## Flag Field

The flag pattern used is:

01111110

This identifies the start and end of a frame.

---

# 5. Types of HDLC Stations

## 1. Primary Station

* Controls communication
* Sends commands

## 2. Secondary Station

* Operates under primary station
* Sends responses

## 3. Combined Station

* Can act as both primary and secondary

---

# 6. Modes of HDLC Operation

## 1. Normal Response Mode (NRM)

* Secondary station transmits only when permitted.
* Used in master-slave networks.

## 2. Asynchronous Response Mode (ARM)

* Secondary can transmit without permission.
* Less commonly used.

## 3. Asynchronous Balanced Mode (ABM)

* Both stations have equal responsibility.
* Most widely used mode.

---

# 7. Types of HDLC Frames

## 1. Information Frame (I-Frame)

Used for:

* Carrying user data
* Flow control
* Error control

## 2. Supervisory Frame (S-Frame)

Used for:

* Acknowledgment
* Error handling
* Flow management

Examples:

* RR → Receive Ready
* RNR → Receive Not Ready
* REJ → Reject

## 3. Unnumbered Frame (U-Frame)

Used for:

* Link management
* Connection setup
* Disconnection

---

# 8. Working Principle of HDLC (Step-by-Step)

### Example:

Sender wants to transmit data to receiver.

## Step 1:

Sender creates HDLC frame.

## Step 2:

Frame fields added:

* Flag
* Address
* Control
* Data
* FCS

## Step 3:

Frame transmitted through communication channel.

## Step 4:

Receiver checks FCS.

### If frame is correct:

✅ ACK sent

### If error occurs:

❌ Frame rejected and retransmission requested.

## Step 5:

Sender retransmits lost/corrupted frames.

---

# 9. Bit Stuffing in HDLC

HDLC uses bit stuffing to avoid confusion with flag patterns.

## Rule:

Whenever five consecutive 1s occur in data:

* Sender inserts a 0.

### Example:

Data:
111110

After Bit Stuffing:
1111100

Receiver removes stuffed bits during reception.

### Purpose:

* Prevents accidental flag detection
* Maintains synchronization

---

# 10. Error Control in HDLC

HDLC uses:

* CRC (Cyclic Redundancy Check)
* Automatic Repeat Request (ARQ)

## Types of Errors Handled:

* Lost frames
* Corrupted frames
* Duplicate frames

## Error Handling Process:

* Receiver detects error
* Sends REJ frame
* Sender retransmits frame

---

# 11. Flow Control in HDLC

HDLC prevents receiver overflow using:

## Sliding Window Mechanism

* Multiple frames transmitted continuously
* Receiver controls data flow

### Benefits:

* Better efficiency
* Reduced waiting time
* Higher throughput

---

# 12. Advantages of HDLC

✅ Reliable communication
✅ High efficiency
✅ Error detection capability
✅ Supports full duplex communication
✅ Suitable for high-speed networks
✅ Better synchronization

---

# 13. Disadvantages of HDLC

❌ Complex implementation
❌ Requires synchronization
❌ More overhead due to control fields
❌ Difficult for low-speed systems

---

# 14. Comparison with PPP Protocol

| Feature         | HDLC         | PPP              |
| --------------- | ------------ | ---------------- |
| Type            | Bit-oriented | Byte-oriented    |
| Error Detection | Yes          | Yes              |
| Authentication  | No           | Yes              |
| Efficiency      | High         | Moderate         |
| Used In         | WAN links    | Internet dial-up |

---

# 15. Real-Time Applications 🌍

## 1. WAN Communication

Used in routers for reliable data transfer.

### Result:

* Stable network communication
* Reduced transmission errors

---

## 2. Satellite Communication

HDLC handles long-distance transmission efficiently.

### Result:

* Reliable communication
* Proper synchronization

---

## 3. ISDN Networks

Used for digital communication systems.

### Result:

* High-speed data transfer
* Efficient communication

---

## 4. Industrial Automation

Machines exchange data using HDLC.

### Result:

* Accurate monitoring
* Reliable control systems

---

## 5. Banking Networks

Secure transmission between servers and ATMs.

### Result:

* Reliable financial communication
* Reduced data corruption

---

## 6. Wireless Communication

Used in radio and telecom systems.

### Result:

* Better synchronization
* Error-free communication

---

# 16. Numerical Example

Given:
Frame data contains:
111111

Using bit stuffing:
After five consecutive 1s, insert 0.

Result:
1111101

---

# 17. Important Points for Exams ⭐

* HDLC is a bit-oriented protocol
* Uses synchronous communication
* Uses CRC for error detection
* Bit stuffing is very important
* Flag field = 01111110
* Supports full duplex communication
* Three frame types → I, S, U

---

# 18. Practice Questions

## A. Fill in the Blanks

1. HDLC operates at the __________ layer.
2. HDLC is a __________ oriented protocol.
3. The flag field in HDLC is __________.
4. HDLC uses __________ for error detection.
5. __________ stuffing is used in HDLC.

---

## B. Match the Following

| Column A        | Column B                 |
| --------------- | ------------------------ |
| 1. HDLC         | a. Error detection       |
| 2. CRC          | b. Bit-oriented protocol |
| 3. Flag field   | c. Frame boundary        |
| 4. Bit stuffing | d. Synchronization       |

---

## C. Multiple Choice Questions (MCQ)

### 1. HDLC belongs to:

A) Network Layer
B) Transport Layer
C) Data Link Layer ✅
D) Application Layer

### 2. HDLC is:

A) Character-oriented
B) Bit-oriented ✅
C) Analog protocol
D) Wireless protocol

### 3. Which technique is used in HDLC?

A) Byte stuffing
B) Bit stuffing ✅
C) Encryption
D) Compression

---

## D. Short Answer Questions

1. Define HDLC protocol.
2. What is bit stuffing?
3. Explain HDLC frame structure.
4. Differentiate I-frame and S-frame.
5. What is the purpose of CRC?

---

## E. Long Answer Questions

1. Explain HDLC protocol with diagram.
2. Describe HDLC frame structure.
3. Explain modes of HDLC operation.
4. Discuss advantages and disadvantages of HDLC.
5. Explain bit stuffing with example.

---

# 19. Flow Diagram (Exam Drawing)

Sender → Create Frame → Add CRC → Transmit Frame → Receiver

Receiver:

* Checks FCS
* If correct → ACK
* If error → REJ

Sender → Retransmit Frame

---

# 20. Conclusion

HDLC is one of the most reliable and efficient Data Link Layer protocols used in communication systems. It provides proper synchronization, flow control, and error handling, making it suitable for modern high-speed and long-distance communication networks.

It remains an important protocol in:

* WAN communication
* Satellite systems
* Industrial networks
* Telecom infrastructure
