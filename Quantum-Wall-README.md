# Quantum Wall

An interactive demo that shows how post-quantum encryption works, built with React and TypeScript.

![React](https://img.shields.io/badge/React_18-20232A?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0F172A?style=flat-square&logo=tailwindcss)

> [!NOTE]
> Quantum Wall is an educational demo. The certification and government labels in the interface are for illustration only, so please use sample text when you try it.

## What it shows

| Page | What you can do |
|---|---|
| **Platform** | Read an overview and start a guided demo |
| **Encryption** | Enter a message and follow the encryption steps in a live log |
| **Decryption** | Look up a message by its reference ID |
| **Handshake** | Step through an ML-KEM key exchange, explained stage by stage |
| **Circuit Lab** | See a small quantum circuit (Hadamard, CNOT, measure) and sample results |

## How the demo works

- **Encryption and decryption** use a separate backend service. When the service is offline, the app switches to **simulation mode** and shows sample output, so the demo always works.
- **Handshake and Circuit Lab** are interactive simulations that run fully in the browser and make each step easy to follow.

## Run it

The repository includes a ready-made build. You need [Node.js](https://nodejs.org).

```bash
git clone https://github.com/Tanish1567/Quantum-Wall.git
cd Quantum-Wall
npx serve dist
```

Open the address shown in the terminal.

## Project structure

```
src/
  pages/        One file per page
  components/   Shared UI and animations
  lib/          Helper functions
public/         Images
dist/           Ready-made build
```

## Author

[Tanish Pawar](https://github.com/Tanish1567)
