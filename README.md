# 🏥 MedBlock – AI-Powered Doctor–Patient Visit Health Summarizer

### LLM-Based Medical Summarization with Blockchain and IPFS

MedBlock is an AI-powered healthcare documentation system designed to simplify and improve the way medical information is recorded, summarized, and stored.

During doctor–patient consultations, important medical information such as symptoms, diagnoses, medications, dosage instructions, and precautions can sometimes be forgotten or recorded incompletely.

MedBlock addresses this problem by using **Artificial Intelligence, Large Language Models (LLMs), Speech-to-Text (ASR), Optical Character Recognition (OCR), Blockchain, and IPFS** to convert doctor–patient conversations and handwritten prescriptions into structured and understandable medical summaries.

The system also provides secure and tamper-evident medical record management, helping patients and healthcare professionals access important medical information more conveniently.

---

## 🚀 Key Features

### 1. 🎙️ Real-Time Speech-to-Text
- Captures doctor–patient conversations during medical consultations.
- Converts spoken conversations into text using Speech-to-Text technology.
- Helps reduce manual documentation efforts.
- Supports the creation of digital consultation records.

### 2. 🤖 AI-Based Medical Summarization
- Uses Large Language Models (LLMs) to process consultation transcripts.
- Extracts important medical information.
- Generates structured summaries containing:
  - Patient symptoms.
  - Diagnosis.
  - Prescribed medications.
  - Dosage instructions.
  - Precautions.
  - Follow-up recommendations.
- Converts lengthy conversations into simple and understandable medical summaries.

### 3. 📄 Prescription Analysis Using OCR
- Uploads prescription images for processing.
- Uses OCR technology to extract text from handwritten or printed prescriptions.
- Identifies medication names and dosage information where readable.
- Helps integrate prescription details into the generated medical summary.

### 4. 🔐 Blockchain-Based Security
- Uses blockchain technology to maintain the integrity of medical records.
- Stores medical record hashes and relevant transaction information on the blockchain.
- Helps detect unauthorized modifications to stored records.
- Supports secure and verifiable medical record management.

### 5. ☁️ Decentralized Storage Using IPFS
- Uses the InterPlanetary File System (IPFS) for decentralized medical record storage.
- Stores encrypted medical documents and generates unique Content Identifiers (CIDs).
- Records relevant file references and integrity information.
- Reduces dependence on a single centralized storage location.

### 6. 🔒 Data Encryption
- Uses AES encryption to protect sensitive medical information.
- Applies SHA-256 hashing to verify record integrity.
- Helps maintain confidentiality and prevent unnoticed modifications.

### 7. 👨‍⚕️ Doctor and Patient Management
- Provides role-based access for doctors and patients.
- Allows doctors to review and edit AI-generated summaries.
- Helps patients access their consultation history.
- Supports organized digital medical documentation.

### 8. 📑 Medical Report Generation
- Generates structured medical summaries.
- Makes important consultation information easier to understand.
- Supports digital report sharing and downloading.

---

## 🏗️ System Architecture

MedBlock follows an integrated AI and blockchain-based architecture.

**System Workflow:**

```text
       Doctor–Patient Consultation
                  |
                  v
          Audio Recording
                  |
                  v
          Speech-to-Text
                  |
                  v
          Consultation Transcript
                  |
                  |
Prescription Image
        |
        v
     OCR Processing
        |
        v
Extracted Prescription Text
        |
        v
   AI-Based Processing
        |
        v
     LLM Summarization
        |
        v
   Structured Medical Summary
        |
        v
     Doctor Verification
        |
        v
      AES Encryption
        |
        v
     Store on IPFS
        |
        v
    Generate IPFS CID
        |
        v
  SHA-256 Hash Generation
        |
        v
  Blockchain Transaction
        |
        v
 Secure Medical Record Access
```

---

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Frontend | React.js, Tailwind CSS |
| Backend | Node.js, Express.js |
| Programming Language | JavaScript |
| AI / LLM | Google Gemini API |
| OCR | Mistral OCR |
| Speech Processing | Speech-to-Text (ASR) |
| Blockchain | Ethereum |
| Smart Contracts | Solidity |
| Blockchain Development | Hardhat |
| Decentralized Storage | IPFS |
| Encryption | AES |
| Hashing | SHA-256 |
| Wallet Integration | MetaMask |
| Development Environment | Visual Studio Code |

---

## ⚙️ How MedBlock Works

**Step 1: Consultation Recording**

The system captures the conversation between the doctor and patient during their medical consultation.

**Step 2: Speech-to-Text Conversion**

The recorded audio is converted into a text transcript using speech recognition technology.

**Step 3: Prescription Processing**

The doctor or patient uploads a prescription image. OCR extracts available medical information from the image.

**Step 4: AI-Based Summarization**

The consultation transcript and extracted prescription information are processed using an LLM to generate a structured medical summary.

**Step 5: Doctor Verification**

The doctor reviews the generated summary and makes necessary corrections before final approval.

**Step 6: Encryption and Decentralized Storage**

The verified medical summary is encrypted using AES and stored on IPFS.

**Step 7: Blockchain Integration**

A SHA-256 hash and relevant record references are associated with a blockchain transaction to support integrity verification.

**Step 8: Medical Record Access**

Authorized users can access the relevant medical records through the application.

---

## 🧠 Hallucination Mitigation

Since MedBlock is designed for healthcare documentation, the accuracy of generated medical information is important.

The following approaches are considered to reduce LLM hallucinations:

- **Transcript-Based Summarization:** Generate summaries using the provided consultation transcript and prescription information.
- **Prompt Engineering:** Instruct the LLM not to invent missing medical details.
- **Doctor Verification:** Require medical professional review before finalizing summaries.
- **Prescription Validation:** Cross-check medication and dosage information against extracted prescription text.
- **Secure Storage:** Store verified medical summaries rather than unverified AI-generated outputs.

*Note: AI-generated summaries are intended to support medical documentation and should not replace professional medical judgment.*

---

## 📂 Project Structure

The following is an illustrative project structure. Adjust it according to the actual folders in your repository.

```text
MedBlock/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── assets/
│   │   └── App.jsx
│   ├── package.json
│   └── index.html
│
├── backend/
│   ├── routes/
│   ├── controllers/
│   ├── services/
│   ├── middleware/
│   ├── server.js
│   └── package.json
│
├── blockchain/
│   ├── contracts/
│   ├── scripts/
│   ├── test/
│   └── hardhat.config.js
│
├── docs/
│
├── .gitignore
└── README.md
```

---

## 💻 Installation and Setup

### Prerequisites

Make sure you have installed:

- Node.js and npm.
- Git.
- MetaMask browser extension.
- Visual Studio Code.
- Required API credentials.
- Hardhat development environment.

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

```bash
cd MedBlock
```

### 2. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

### 3. Backend Setup

Open another terminal:

```bash
cd backend
npm install
```

Configure the required environment variables in your `.env` file.

Start the backend:

```bash
npm start
```

### 4. Blockchain Setup

```bash
cd blockchain
npm install
```

Compile smart contracts:

```bash
npx hardhat compile
```

Deploy the smart contracts using the appropriate Hardhat network configuration:

```bash
npx hardhat run scripts/deploy.js --network sepolia
```

*Note: Deployment commands and configuration may vary depending on your actual project setup.*

---

## 🔑 Environment Variables

Create a `.env` file in the appropriate backend directory.

Example:

```env
PORT=5000

GEMINI_API_KEY=your_gemini_api_key

MISTRAL_API_KEY=your_mistral_api_key

IPFS_API_KEY=your_ipfs_api_key

BLOCKCHAIN_RPC_URL=your_rpc_url

PRIVATE_KEY=your_wallet_private_key
```

**Important Security Notes:**
- Never upload your `.env` file to GitHub.
- Never expose private keys or API credentials.
- Add `.env` to `.gitignore`.
- Use test networks during development.
- Do not store sensitive medical information directly on a public blockchain.

---

## 🎯 Project Objectives

1. Automate medical documentation using AI and speech recognition.
2. Convert lengthy doctor–patient conversations into structured summaries.
3. Extract important information from prescription images using OCR.
4. Reduce manual documentation efforts for healthcare professionals.
5. Improve the security and integrity of digital medical records.
6. Use blockchain and IPFS for decentralized and verifiable record management.
7. Provide patients with easier access to their medical consultation history.

---

## 🔮 Future Enhancements

- Support for additional regional languages such as Marathi, Hindi, and Tamil.
- Improved handwritten prescription recognition.
- Advanced medical terminology extraction.
- Integration with hospital management systems.
- Mobile application for patients and doctors.
- Enhanced role-based access control.
- Improved AI validation and hallucination detection.
- Integration with healthcare standards such as HL7 FHIR.

---

## 🎓 Project Information

**Project Name:** MedBlock – LLM-Based Doctor–Patient Visit Health Summarizer

**Domain:** Artificial Intelligence | Healthcare | Blockchain | Web Development

**Project Type:** Final Year Engineering Project

**Core Concept:** AI-powered medical summarization with decentralized and secure medical record management.

---

## 👨‍💻 Contributors

Developed as a Final Year Engineering Project by:

**Project Team:** Group 18

**Department:** Artificial Intelligence and Data Science

**College:** Vidya Pratishthan's Kamalnayan Bajaj Institute of Engineering and Technology (VPKBIET), Baramati.

---

## 📜 Disclaimer

MedBlock is an academic project developed for educational and research purposes. AI-generated medical summaries may contain errors and must be reviewed by qualified healthcare professionals. The application is not intended to replace professional medical diagnosis, treatment, or clinical decision-making.

---

## ⭐ Support

If you find this project interesting, consider giving this repository a ⭐ on GitHub.

Your feedback and suggestions are always welcome!
