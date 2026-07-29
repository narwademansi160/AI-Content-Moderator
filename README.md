# 🛡️ AI Content Moderator

An advanced, AI-powered system designed to automatically analyze, filter, and moderate user-generated content (text, images, and video) in real-time. Built to keep online spaces safe, clean, and compliant.

---

## ⚡ Quick Navigation

| [🚀 Features](#-key-features) | [📦 Quick Start](#-quick-start) | [⚙️ Configuration](#-configuration) | [🔍 API Demo](#-api-quick-play) | [❓ FAQ](#-faq) | [🤝 Contributing](#-contributing) |
| :---: | :---: | :---: | :---: | :---: | :---: |

---

## 🏆 Key Features

<details open>
<summary><b>🔍 Text Moderation (Click to Collapse/Expand)</b></summary>

- **Profanity & Hate Speech Detection**: Real-time evaluation of slur databases, aggressive language, and hate speech.
- **Sentiment & Tone Analysis**: Detects negativity, cyberbullying, harassment, and toxic patterns.
- **PII Leakage Prevention**: Automatically flags or redacts personally identifiable information (Emails, SSNs, Phone numbers).
- **Multi-language Support**: Seamless detection across 40+ global languages using advanced NLP.

</details>

<details>
<summary><b>🖼️ Image & Media Moderation (Click to Collapse/Expand)</b></summary>

- **NSFW & Adult Content Detection**: Robust object detection and classification models to filter inappropriate imagery.
- **Violence & Gore Filtering**: Flags graphic content, blood, and weapons.
- **Optical Character Recognition (OCR)**: Detects and moderates harmful or banned text embedded in uploaded images.
- **Meme & Text-on-Image Scan**: Evaluates safe-for-work indicators on modern internet-culture graphics.

</details>

<details>
<summary><b>⚙️ Dynamic Moderation Rules (Click to Collapse/Expand)</b></summary>

- **Threshold Tuning**: Adjust sensitivity limits for hate speech, violence, and adult content per application/tenant.
- **Custom Blocklists & Allowlists**: Dynamic rule updates with instant propagation without redeployment.
- **Webhook Alerts**: Trigger downstream actions or human-in-the-loop approvals immediately when violating content is detected.

</details>

---

## 🚀 Quick Start

Follow the simple setup steps below to spin up your local moderation service.

### 📋 Prerequisites

- **Node.js** v18+ or **Python** 3.10+ (depending on implementation preference)
- An active API key from your selected AI provider (e.g. OpenAI, Azure Cognitive Services, Hugging Face, etc.)

### 🛠️ Step-by-Step Installation

<details>
<summary><b>1. Clone & Install Dependencies (Click to Expand)</b></summary>

```bash
# Clone the repository
git clone https://github.com/AI-Content-Moderator/AI-Content-Moderator.git

# Navigate into the project directory
cd AI-Content-Moderator

# Install package dependencies
npm install  # (For Node/TypeScript/NextJS implementations)
# OR
pip install -r requirements.txt  # (For Python-based core)
```

</details>

<details>
<summary><b>2. Environment Configuration (Click to Expand)</b></summary>

Create a `.env` file in the root directory and add your keys:

```env
# Server configuration
PORT=8080
ENV=development

# Core AI API Keys
AI_PROVIDER=openai
OPENAI_API_KEY=your-openai-api-key-here

# Database / Storage (if applicable)
DATABASE_URL=postgresql://user:password@localhost:5432/moderation_db

# Moderation Custom Limits (0.0 to 1.0)
NSFW_THRESHOLD=0.85
TOXICITY_THRESHOLD=0.75
```

</details>

<details>
<summary><b>3. Running the Service (Click to Expand)</b></summary>

Start the development server:

```bash
# Start in development mode
npm run dev
# OR
python main.py
```

Open [http://localhost:8080](http://localhost:8080) to access the Interactive API Playground.

</details>

---

## 🔍 API Quick Play

Here is how you can interact with our moderation API using `curl`. Click on the endpoints below to see the interactive payload schemas.

<details>
<summary><b>POST /api/v1/moderate/text (Moderate Text Input)</b></summary>

### Request Payload
```json
{
  "text": "This is an extremely toxic sentence that is meant to harass someone.",
  "language": "en",
  "redact_pii": true
}
```

### Response Format
```json
{
  "flagged": true,
  "categories": {
    "toxicity": 0.92,
    "harassment": 0.88,
    "hate_speech": 0.12,
    "nsfw": 0.01
  },
  "pii_detected": [],
  "redacted_text": "This is an extremely toxic sentence that is meant to harass someone.",
  "action": "FLAG_FOR_REVIEW"
}
```

</details>

<details>
<summary><b>POST /api/v1/moderate/image (Moderate Image Input)</b></summary>

### Request Payload
```json
{
  "image_url": "https://example.com/assets/uploaded_image.png",
  "ocr_enabled": true
}
```

### Response Format
```json
{
  "flagged": true,
  "categories": {
    "adult_content": 0.98,
    "violence": 0.05,
    "medical": 0.02,
    "spoof": 0.01
  },
  "ocr_text": "Free cash click here!",
  "action": "BLOCK"
}
```

</details>

---

## 💡 How It Works (High-Level Architecture)

Below is an overview of the request flow when a user submits content:

```
  ┌─────────────────┐
  │  Client Submit  │
  └────────┬────────┘
           │
           ▼
  ┌─────────────────┐
  │  API Gateway &  │
  │   Rate Limiter  │
  └────────┬────────┘
           │
           ▼
  ┌─────────────────┐
  │  Custom Rules & │◄───[ Custom Blocklists / Allogroups ]
  │  Allow/Deny     │
  └────────┬────────┘
           │ (If undetermined)
           ▼
  ┌─────────────────┐
  │   AI Pipeline   │◄───[ Text NLP Model / Vision Object Detection ]
  │    Moderation   │
  └────────┬────────┘
           │
           ▼
  ┌─────────────────┐
  │ Decision Engine │───► [ High Risk: Auto-Block ]
  │ & Threshold     │───► [ Medium Risk: Flag / Human-in-the-Loop ]
  │   Evaluation    │───► [ Low Risk: Approve & Store ]
  └─────────────────┘
```

---

## ❓ FAQ

<details>
<summary><b>How fast is the moderation check? (Click to Expand)</b></summary>

Text checks usually respond within **50ms - 150ms**. Image moderation, utilizing deeper computer vision inference pipelines, normally takes **200ms - 450ms** depending on image dimensions and OCR settings.

</details>

<details>
<summary><b>Can I train custom models on my own data? (Click to Expand)</b></summary>

Yes! Our classification heads can be fine-tuned or injected with custom semantic vectors. Check the `/docs/training.md` page for detailed steps on preparing dataset JSONs and deploying customized weights.

</details>

<details>
<summary><b>How are False Positives / False Negatives handled? (Click to Expand)</b></summary>

The system implements a robust **Human-in-the-Loop (HITL)** queue. Actions falling within borderline confidence boundaries (e.g., 0.70 to 0.80) are logged and forwarded to a reviewer dashboard. Once reviewed, decision corrections are saved to improve the system's accuracy over time.

</details>

---

## 🤝 Contributing

Contributions make the open-source community an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.
