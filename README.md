# 🤖 Gemini README Generator

A powerful, standalone web application that leverages the Google Gemini API to instantly generate professional, context-aware `README.md` files for any project framework. Built purely with Vanilla JavaScript, HTML, and Tailwind CSS for maximum efficiency and ease of deployment.

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Framework](https://img.shields.io/badge/Framework-VanillaJS%2FHTML-yellowgreen.svg)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![AI Model](https://img.shields.io/badge/AI%20Model-Gemini%202.5%20Flash-0477b7?logo=google&logoColor=white)](https://ai.google.dev/models/gemini)
[![Built By](https://img.shields.io/badge/Built%20By-Bornosoftnr-1e40af)](https://bornosoftnr.com/)

---

## 📖 Table of Contents

1.  [Overview](#overview)
2.  [Key Features](#key-features)
3.  [Prerequisites](#prerequisites)
4.  [Installation](#installation)
5.  [Usage Guide](#usage-guide)
6.  [Project Structure](#project-structure)
7.  [Configuration & Settings](#configuration--settings)
8.  [Contributing](#contributing)
9.  [License](#license)
10. [Contact](#contact)

---

## 1. Overview

Writing comprehensive and accurate documentation is critical but time-consuming. The Gemini README Generator solves this by integrating the advanced language capabilities of the Gemini API directly into a lightweight, client-side application.

This project is unique because it runs entirely on static files (HTML, CSS via CDN, and Vanilla JavaScript), making it highly portable and requiring no complex backend setup or build process (no `npm install` needed). Users simply provide a detailed project description, select the framework (React, Node, Python, etc.) and desired length, and the AI generates a complete, professional Markdown file instantly.

### Core Technologies

*   **Frontend:** Vanilla JavaScript, HTML5
*   **Styling:** Tailwind CSS (via CDN)
*   **Markdown Rendering:** Marked.js (via CDN)
*   **Intelligence:** Google Gemini API (Model: `gemini-2.5-flash-preview-09-2025`)

---

## 2. Key Features

The generator is designed for speed, flexibility, and comprehensive output generation tailored to modern development workflows.

*   **AI-Powered Generation:** Utilizes the cutting-edge Gemini 2.5 Flash model for fast, relevant, and context-aware documentation generation based on project details and framework.
*   **Framework Contextualization:** Automatically tailors installation and usage steps (e.g., specific package managers, file structures) based on the selected project type (e.g., Next.js, Django, Data Science).
*   **Customizable Detail:** Offers four distinct output lengths (Short, Medium, Long, Extra Long) allowing users to control the verbosity and depth of the generated sections.
*   **Persistent API Key Storage:** Securely stores the user's Gemini API Key locally using `localStorage`, eliminating the need to re-enter the key on subsequent visits.
*   **Live Markdown Preview:** Renders the generated Markdown output into clean, styled HTML in real-time using Marked.js, ensuring the user can review formatting before copying.
*   **One-Click Copy:** Dedicated button for copying the raw Markdown content to the clipboard effortlessly.
*   **Responsive Design:** Fully mobile-responsive interface built with Tailwind CSS, ensuring usability on desktops, tablets, and mobile devices.

---

## 3. Prerequisites

Since this application interacts directly with the Google Gemini API, you must have an active API Key.

*   **Web Browser:** A modern web browser (Chrome, Firefox, Edge, Safari).
*   **Gemini API Key:** Obtain a key from the Google AI Studio.

> ⚠️ **Important Security Note:** Your API key is stored only in your browser's `localStorage` and is never sent to any external server other than Google's API endpoint.

---

## 4. Installation

Due to its Vanilla JS architecture, setup is extremely straightforward. No environment setup or build steps are required.

### 4.1. Cloning the Repository

Start by cloning the project files to your local machine:

```bash
# 1. Clone the repository
git clone https://github.com/yourusername/gemini-readme-generator.git
# Replace 'yourusername' with the actual repository location

# 2. Navigate to the project directory
cd gemini-readme-generator
```

### 4.2. Running Locally

The application runs directly in your browser.

```bash
# 3. Open the main file in your default web browser
# (Use the command appropriate for your OS)
open index.html 
# OR
start index.html
```

Once opened, the application should load immediately. The final step is to configure your API key.

---

## 5. Usage Guide

Follow these steps to generate your first professional README file:

### Step 1: Configure the API Key

1.  Click the **Settings Icon** (⚙️) in the top-right corner of the header.
2.  A modal will appear, prompting you for your **Gemini API Key**.
3.  Paste your key into the input field. Use the eye icon to toggle visibility.
4.  Click the **Save Settings** button. The key will be saved locally in your browser.

### Step 2: Define Project Parameters

In the left-hand panel, configure the README generation settings:

1.  **Project Framework:** Select the appropriate framework from the dropdown menu (e.g., `Node.js (Backend/CLI)`, `Next.js App`). This selection is vital for ensuring accurate installation instructions.
2.  **Length & Detail:** Select the desired level of detail. For highly complex projects, choose `Extra Long`.
3.  **Project Description & Key Features:** Enter a detailed, descriptive summary of your project. Include:
    *   The project's goal.
    *   Specific libraries or databases used.
    *   Core functionality (e.g., "features real-time chat via WebSockets and stores data in PostgreSQL").

### Step 3: Generate and Review

1.  Click the **Generate README** button.
2.  A loading overlay will appear while the application contacts the Gemini API.
3.  Once complete, the raw Markdown text will appear in the **Generated README.md** textarea, and the rendered HTML will appear in the **Live Preview** section below it.
4.  Review the generated content for accuracy and required style.

### Step 4: Copy Output

1.  If satisfied with the output, click the **Copy Markdown** button next to the output title.
2.  Paste the generated content directly into a new `README.md` file in your project repository.

---

## 6. Project Structure

The project maintains a minimal and clean structure typical of a Vanilla JavaScript application.

```
gemini-readme-generator/
├── index.html          # Main application file (HTML structure, CDN links, and all JS logic)
├── README.md           # This file
└── LICENSE             # Project license file
```

### Key Logic Implementation (`index.html <script>`)

The core functionality resides within the single `<script>` tag in `index.html`.

| Function/Variable | Description |
| :--- | :--- |
| `API_KEY_STORAGE_KEY` | Constant for retrieving the key from `localStorage`. |
| `loadApiKey()` | Checks `localStorage` on load and prompts the user if the key is missing. |
| `showApiKeyModal()`/`hideApiKeyModal()` | Controls the visibility and transitions of the settings modal. |
| `generateReadme()` | The primary asynchronous function that constructs the detailed prompt, handles API calls to Gemini, and implements **exponential backoff for retries** (`sleep(attempt)` function). |
| `updatePreview()` | Uses `marked.parse()` to convert the generated Markdown into rendered HTML for the live preview. |
| `startLoading()`/`stopLoading()` | Manages the full-screen loading overlay and button state during the API request. |

---

## 7. Configuration & Settings

The primary configuration point is the Gemini API Key, which is managed via the **Settings Modal**.

### 7.1. API Model

The model ID is fixed within the JavaScript for performance optimization and reliability.

| Setting | Value | Description |
| :--- | :--- | :--- |
| **Model ID** | `gemini-2.5-flash-preview-09-2025` | Selected for its optimal balance of speed and complex reasoning, perfect for structured text generation like READMEs. |

### 7.2. Error Handling

The generation process includes robust error handling:

*   **Empty Key:** Prompts the user to enter the key and shows the settings modal.
*   **Network/API Errors (429 Rate Limit):** Implements an exponential backoff strategy (up to 3 retries) to manage temporary rate limits gracefully.
*   **Unauthorized Key:** Explicitly alerts the user if the API key is invalid or unauthorized and reopens the settings modal.

---

## 8. Contributing

We welcome contributions to enhance the functionality, styling, or documentation of this tool. Whether you're adding new features, improving the prompt engineering, or fixing bugs, please follow these guidelines.

### 8.1. Guidelines

1.  **Fork** the repository on GitHub.
2.  **Clone** your forked repository:
    ```bash
    git clone https://github.com/your-username/gemini-readme-generator.git
    ```
3.  **Create a new branch** for your feature or fix:
    ```bash
    git checkout -b feature/awesome-new-feature
    ```
4.  **Make your changes**. Since all logic is contained in `index.html`, focus on clarity and clean Vanilla JS practices.
5.  **Commit your changes** with a descriptive message:
    ```bash
    git commit -m "feat: Add support for custom badge input fields"
    ```
6.  **Push** the changes to your fork:
    ```bash
    git push origin feature/awesome-new-feature
    ```
7.  **Open a Pull Request** against the `main` branch of the original repository.

### 8.2. Prompt Improvement

If you discover a way to significantly improve the quality of the generated READMEs (e.g., by refining the `systemPrompt` or the structure of the `userQuery`), please submit your optimized prompt template via a Pull Request or Issue detailing the improvements.

---

## 9. License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2024 Bornosoftnr

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 10. Contact

If you have questions, feedback, or need assistance, feel free to reach out:

*   **Website:** [bornosoftnr.com](https://bornosoftnr.com/)
*   **Email:** support@bornosoftnr.com
