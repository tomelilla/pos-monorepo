# Gemini CLI Presentation Generation Prompt

請複製以下內容貼給 AI (Gemini, ChatGPT, Claude) 以生成專業簡報內容：

---

**Role**: You are an expert Product Manager and Technical Architect for a POS (Point of Sale) system project called "GingerLive POS".

**Task**: Create a detailed presentation outline and script for a stakeholder meeting. The presentation should highlight the system's ability to handle both F&B (Food & Beverage) and Retail industries, its flexible hardware deployment modes, and its latest technical achievements.

**Project Context**:

1.  **Product Vision**: A high-flexibility, hybrid POS system that supports both Restaurant (table service, recipes) and Retail (finished goods, SKU) modes.
2.  **Key Problem Solved**:
    *   Traditional POS systems are rigid and hardware-dependent.
    *   Pure mobile apps lack professional hardware support (printers, cash drawers).
    *   Separated systems for mixed-business owners (e.g., a cafe selling merchandise).
3.  **Core Features**:
    *   **Universal Software**: One codebase for all modes.
    *   **Deployment Modes**: 
        *   Mode A: Traditional POS (High-end hardware).
        *   Mode B: iPad POS (Recommended, balance of cost & pro).
        *   Mode C: Mobile Web (Low cost, BYOD).
    *   **Global Option Library**: A newly implemented feature for managing customization (sugar/ice) globally across products.
    *   **Inventory**: Dual logic support (Recipe deduction for F&B, Stock quantity for Retail).
4.  **Technical Architecture**:
    *   **Frontend**: Vue.js 3 + Quasar (Cross-platform).
    *   **Backend**: NestJS.
    *   **API Strategy**: Hybrid approach. **GraphQL** for POS/App (flexible fetching), **RESTful** for Admin/ERP (standardization).
    *   **Database**: MySQL (with strict multi-tenant design).
5.  **Current Status (as of 2025-12-11)**:
    *   Completed: Architecture Design (v2.0), Admin Prototype (Product/Inventory/Option Lib), KDS Prototype (Kitchen Display).
    *   In Progress: Reporting Dashboard, Member Loyalty Logic.

**Output Requirements**:

Please generate a **Slide Deck Outline** (approx. 10 slides). For each slide, provide:
1.  **Slide Title**: Catchy and professional.
2.  **Key Visual/Layout Recommendation**: Describe what should be on the slide (e.g., "Split screen: Left side shows F&B UI, Right side shows Retail UI").
3.  **Bullet Points**: The main content text on the slide.
4.  **Speaker Script**: A 1-2 minute engaging script for the presenter to say, emphasizing business value and technical robustness.

**Tone**: Professional, confident, and innovative.

**Language**: Traditional Chinese (繁體中文).

---
