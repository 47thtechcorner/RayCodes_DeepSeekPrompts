# DeepSeek V4 vs Claude vs Qwen - AI Coding Tests

Welcome to the official code repository for my YouTube video testing the newly released DeepSeek V4 models! In this repo, you will find the exact prompts and code structures used to test the reasoning, tool calling, and extreme output capabilities of DeepSeek V4, Claude, and Qwen 3.6.

## 📺 Watch the Full Video
[https://youtu.be/gt-YL4NW6TU]

## 🚀 Official Links
- [DeepSeek Official Chat](https://chat.deepseek.com/)
- [DeepSeek V4 Release Notes & API](https://api-docs.deepseek.com/news/news260424)

## 🧪 Test Prompts

Copy and paste these exact prompts into your AI coding agents or web interfaces to replicate the tests shown in the video.

### The "Always-On" Reasoning Test (Logic & Speed):
"I have 5 identical sealed boxes. Inside one box is a heavy gold coin; the other four contain lighter silver coins of equal weight. I have a balance scale that can only be used exactly twice. Explain step-by-step how I can guarantee finding the gold coin. Output the final step in JSON format."

### The High-Volume Tool Call Stress Test:
"You are an autonomous agent managing a file system. You need to: 1) Create a directory named '/sys_logs', 2) Generate 3 python files inside it named 'auth.py', 'net.py', and 'db.py', 3) Write a basic logging class into each, and 4) Delete any file ending in '.tmp'. Provide the exact sequential function calls required assuming standard POSIX file-system tools."

### The Single-Shot Canvas UI Generation (Creative Polish):
"Write a single, complete HTML file using only <canvas> and vanilla JavaScript to render a fully playable, retro-style Ping Pong game. It must include a score counter, a paddle controlled by the mouse, a bouncing ball with accelerating speed, and colorful neon aesthetics. Do not use external assets."

### The Extreme Output / Refactoring Test:
"Generate a comprehensive, 10-chapter technical specification document for a scalable real-time chat application using WebSockets, Redis, and Go. Each chapter must be at least 500 words, including database schemas, API route definitions, and error-handling flowcharts in Mermaid.js."

### The Ambiguous Edge-Case Resolution:
"Review this snippet: def process_data(data): return [d for d in data if d['status'] == 'active' and d.get('age', 0) > 18]. The codebase frequently passes dictionary items missing both the 'status' and 'age' keys, which causes fatal runtime errors in production. Rewrite this function to be maximally robust, and briefly explain your fail-safes."
