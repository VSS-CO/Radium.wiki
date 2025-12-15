# Getting Started

This guide will help you get up and running with **Radium** in just a few minutes.

---

## 📦 Requirements

Before using Radium, make sure you have:

- **Node.js** 16+ (18+ recommended)
- **npm**
- A JavaScript or TypeScript project

---

## 📥 Installation

Install Radium using your preferred package manager:

```bash
npm install radium
```


---

## 🚀 Basic Setup

Import Radium into your project and initialize it:

```js
import { Radium } from "radium";

const radium = new Radium();
radium.init();
```
At this point, Radium is ready to be used.


---

## 🧠 How Radium Works

Radium is built around a small core with optional modules.
You only use what you need.

High-level flow:

1. Create a Radium instance


2. Configure it (optional)


3. Register modules / features


4. Run or integrate into your app




---

## ⚙️ Minimal Example

```js
import { Radium } from "radium";

const radium = new Radium({
  debug: true,
});

radium.start();
```


---

## 📚 Next Steps

Read Installation for environment-specific setups

Check Basic Usage for real-world examples

Dive into API Reference for full control



---

If you run into issues, check the FAQ or open an issue on GitHub.