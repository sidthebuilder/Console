# IQuest // CORE TERMINAL

> **Secure Neural Uplink for IQuest-Coder-V1 (40B)**

This is the secure frontend interface for the IQuest-Coder-V1 40B model. It serves as a remote "uplink" console, connecting to a Kaggle-hosted GPU kernel via an Ngrok tunnel.

![Status](https://img.shields.io/badge/SYSTEM-ONLINE-green?style=for-the-badge)
![Security](https://img.shields.io/badge/SECURITY-SHA256-blue?style=for-the-badge)

## 📡 System Architecture

*   **Core**: IQuest-Coder-V1 (40B Parameters) running on Dual T4 GPUs (Kaggle).
*   **Tunnel**: Ngrok TCP Tunnel for public API exposure.
*   **Interface**: Industrial Minimalist HTML/JS Console (Hosted here).

## 🔐 Security

This terminal is protected by a **SHA-256 Client-Side Gate**.
*   **Access Key**: Required for UI initialization.
*   **Connection**: Requires a fresh Ngrok Endpoint URL daily.

## 🚀 Deployment

1.  **Launch Core**: Run the `kernel` script on Kaggle.
2.  **Establish Tunnel**: Run the `tunnel` script to get the Ngrok URL.
3.  **Connect**: Open this site, authenticate, and input the URL.

---
*Property of High-Level Engineering Division.*
