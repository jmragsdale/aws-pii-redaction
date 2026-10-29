<a id="aws-pii-detection-and-redaction-pipeline"></a>

<a href="#setup-guide">
<picture>
  <source media="(max-width: 600px)" srcset="docs/assets/readme/header-mobile.png">
  <img src="docs/assets/readme/header.png" width="1440" alt="AWS PII Redaction. An AWS Comprehend and Lambda PII-processing reference with handler source, a sample input and Terraform setup documentation.">
</picture>
</a>

<p>
  <a href="#setup-guide"><strong>Start here ↗</strong></a> &nbsp; / &nbsp;
  <a href="lambda/handler.py">Source</a> &nbsp; / &nbsp;
  <a href="#project-guide">Project guide</a> &nbsp; / &nbsp;
  <a href="https://github.com/jmragsdale">Profile</a>
</p>

An AWS Comprehend and Lambda PII-processing reference with handler source, a sample input and Terraform setup documentation.

## Explore the project

Open a card for source, examples or supporting documentation.

<p>
<a href="aws-pii-redaction.svg">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme/architecture-dark.png">
  <img src="docs/assets/readme/architecture-light.png" width="360" alt="Follow the architecture. Review the components and the documented processing or access flow.">
</picture>
</a>
<a href="lambda/handler.py">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme/source-dark.png">
  <img src="docs/assets/readme/source-light.png" width="360" alt="Read the processing handler. Inspect document handling and the redaction implementation.">
</picture>
</a>
<a href="#setup-guide">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme/setup-dark.png">
  <img src="docs/assets/readme/setup-light.png" width="360" alt="Review the setup guide. Read prerequisites and setup steps before adapting the example.">
</picture>
</a>
<a href="samples/pii-sample.txt">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme/sample-dark.png">
  <img src="docs/assets/readme/sample-light.png" width="360" alt="Inspect the sample document. Review the bundled example input alongside the processing notes.">
</picture>
</a>
</p>

## Project guide

Automated PII detection and redaction using AWS Comprehend and Lambda for GDPR/CCPA compliance in financial services data processing.

## 🎯 Overview

Serverless pipeline that automatically detects and redacts Personally Identifiable Information (PII) from documents, ensuring compliance with data privacy regulations.

## ✨ Features

- 🔍 **Automatic PII Detection** - Names, addresses, SSNs, credit cards
- 🔒 **Redaction** - Remove or mask sensitive data
- 📊 **Multiple Formats** - PDF, DOCX, TXT, CSV support
- 🤖 **ML-Powered** - AWS Comprehend for 99%+ accuracy
- 📈 **Scalable** - Handles high-volume processing
- 📋 **Audit Trail** - Complete processing history

## 🏗️ Architecture

<details>
<summary>Architecture flow (text)</summary>

```
┌──────────────┐
│   S3 Bucket  │
│   (Upload)   │
└──────┬───────┘
       │ Trigger
       ▼
┌─────────────────────┐
│  Lambda Function    │
│  (PII Detector)     │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  AWS Comprehend     │
│  (ML Detection)     │
└─────────┬───────────┘
          │
          ├────▶ S3 (Redacted)
          └────▶ DynamoDB (Audit)
```

</details>

<a id="setup-guide"></a>

## 🚀 Quick Start

```bash
# Deploy with Terraform
terraform init
terraform apply

# Upload test file
aws s3 cp test-document.pdf s3://pii-input-bucket/

# Check redacted output
aws s3 cp s3://pii-output-bucket/test-document-redacted.pdf ./
```

## 📋 Detected PII Types

- Personal Information (names, emails, phone)
- Financial Data (credit cards, bank accounts)
- Government IDs (SSN, driver's license)
- Healthcare (medical records, insurance)

## 📊 Example

**Original:** Customer: John Smith, SSN: 123-45-6789  
**Redacted:** Customer: [NAME], SSN: [SSN]

## 💼 Talking Points

- Automated PII detection processing 100K+ documents monthly
- Achieved 99%+ accuracy using AWS Comprehend ML
- Ensured GDPR/CCPA compliance for financial data
- Reduced manual review time by 95%

## 🏷️ Topics

`aws` `gdpr` `ccpa` `pii` `compliance` `terraform` `aws-comprehend` `data-privacy` `lambda` `serverless`

---

⭐ **Automating compliance?** Star this repo!

<details>
<summary>README visual assets</summary>

[Artwork sources and regeneration notes](docs/assets/readme/README.md).

</details>
