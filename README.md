# Clothing Trade Visual Novel

A 2D Unity visual novel and wardrobe-trading game where players meet eccentric characters, negotiate trades, and collect modular outfits to customize their appearance. Built around a layered paper-doll system and dynamic dialogue, every trade directly transforms how your character looks—and how NPCs react to you.

---

## Core Gameplay Loop

1. **Meet & Converse:** Encounter distinct NPCs across different locations, each with their own fashion tastes, personality, and available garments.
2. **Negotiate & Trade:** Engage in visual novel dialogue to barter, persuade, or swap clothing items, accessories, and rare fabrics.
3. **Customize Your Look:** Equip newly acquired tops, bottoms, outerwear, footwear, hairstyles, and accessories through the modular paper-doll wardrobe.
4. **Unlock New Reactions:** Your current outfit and style influence how future NPCs perceive you, opening up new dialogue paths and trade opportunities.

---

## Features

* **Modular Paper-Doll Wardrobe System:**
  * Multi-layer 2D character rendering supporting independent body bases, facial features, split front/back hairstyles, tops, bottoms, outerwear, footwear, and accessories.
  * Dynamic color tinting on neutral/grayscale base sprites for expanded outfit and hair color variety without duplicating image assets.
  * Centralized `WardrobeDatabaseSO` (`ScriptableObject`) to manage unlocked garments and sync character visuals across menus and dialogue scenes.
* **Visual Novel Dialogue & Trade UI:**
  * Dual-portrait stage displaying the player on the left, the active NPC on the right, and a scroll-able dialogue/trade interface in the center.
  * Supports rich-text formatting for spoken dialogue, character actions/emotes, and trade offers.

---

## Tech Stack

* **Engine:** Unity (2D URP / Built-in, Unity 2022.3 LTS or Unity 6)
* **UI:** Unity UI (uGUI) & TextMeshPro
* **Art Pipeline:** Krita (modular PNG layers exported on a uniform full-canvas resolution with `Color to Alpha` transparency)

---

## Getting Started

### 1. Open in Unity
1. Clone or download this repository.
2. Open the project folder in **Unity Hub**.
3. Ensure **TextMeshPro** and the **Input System** packages are installed via the Package Manager.
4. Add your scenes (`MainMenu` and the main gameplay/hub scene) to **File > Build Settings**.

### 2. Optional: Local AI Dialogue Setup (Ollama)
If your build uses local LLM-driven dialogue for NPC negotiations:
1. Install **Ollama** from [ollama.com/download](https://ollama.com/download).
2. Pull the default lightweight model in your terminal:
   ```bash
   ollama pull llama3.2
   ```
3. Keep the Ollama service running in the background (`http://localhost:11434`) before pressing **Play** in Unity.

---

## Asset Pipeline Notes

* **Uniform Canvas Alignment:** All body bases, hair layers, and clothing pieces share the same canvas dimensions so any garment snaps cleanly onto the character without manual pivot adjustments.
* **Tint-Ready Garments:** Clothing and hairstyle sprites intended for color variation are de-saturated to light grayscale (`#CCCCCC` midtones) before import so Unity's `Image.color` produces clean, vibrant hues.

---

## License

This project is for personal/indie development.
