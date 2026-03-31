# BGA Framework Overview

## Purpose

This note is a practical summary of the BGA framework overview for coding support.
It is not a full tutorial. It exists so that an AI coding assistant and human developer can quickly align on how BGA applications are structured.

## What BGA is for

BGA helps build an online board game adaptation:

- played in real time
- played by several human players
- played from a web browser
- with rules enforcement on the server side

The main goal of this document is to clarify which component is responsible for what. :contentReference[oaicite:0]{index=0}

## High-level architecture

When implementing a game on BGA, always think in two sides:

- server side
- client side :contentReference[oaicite:1]{index=1}

These two sides have clearly different responsibilities.

---

## Server side responsibilities

The server side has three main components:

### 1. Game database
This stores the current game state.

Examples:
- scores
- token positions
- card locations
- any persistent game data needed to reconstruct the current situation

### 2. Game logic
This contains the game rules.

Its role is to enforce the rules and prevent cheating.
If a move is illegal, the server-side logic must reject it.

### 3. Game resources
These are resources made available to clients, such as:
- images
- stylesheets
- other UI-related assets :contentReference[oaicite:2]{index=2}

---

## Client side responsibilities

The client side is responsible for the user interface.

Typical responsibilities:
- displaying the board and game elements
- reacting to player clicks and interactions
- rendering information received from the server
- updating the visible interface accordingly :contentReference[oaicite:3]{index=3}

The client side uses:

- HTML view
- images
- CSS
- JavaScript 

---

## Technology summary

BGA uses the following technologies at a high level:

- MySQL for the game database
- PHP for game logic
- HTML / CSS / JavaScript for the user interface
- Dojo framework on the JavaScript side :contentReference[oaicite:5]{index=5}

Do not assume a modern React/Vite-style architecture.
BGA is structured around PHP server logic plus browser-side JavaScript UI.

---

## Loading and initialization flow

A useful mental model is:

1. The game is initialized on the server.
2. The client loads page resources such as images, JavaScript, and CSS.
3. The client requests current game data from the server.
4. The UI is rendered from that data. :contentReference[oaicite:6]{index=6}

Two especially important methods:

### `setupNewGame`
Called when a new game starts.
Use it to create the initial game state in the database. 

### `getAllDatas`
Called when the interface is loaded or refreshed.
Use it to return the current visible game data for the current player. 

---

## Important implementation mindset

### Server is the source of truth
Never trust the browser for game legality.
All important rule checks must be validated on the server.

### Client is mainly presentation
The client should present the game state and send player intentions.
The client should not be treated as the authoritative owner of the rules.

### Think in synchronization terms
A BGA game is not just a local app.
Multiple browsers connect to the same game state through the server.
Every implementation choice should respect that model. :contentReference[oaicite:9]{index=9}

---

## Practical guidance for Codex

When editing a BGA project, assume the following:

- PHP files define rule enforcement and game flow
- database structures represent persistent game state
- JavaScript updates the interface and responds to notifications
- HTML/CSS define layout and presentation
- `setupNewGame` initializes the game
- `getAllDatas` rebuilds the visible UI state after load or refresh

Do not propose a React-style refactor unless explicitly requested.
Do not move rule authority to the client.
Do not assume local-only state management.

---

## Common mistakes to avoid

- Treating JavaScript as the primary owner of rules
- Forgetting that the server must reject invalid actions
- Returning too little or too much data in initialization flows
- Designing the game like a single-player local web app
- Ignoring the difference between persistent state and temporary UI rendering

---

## How this should influence MOSAIC later

For MOSAIC on BGA, the default assumption should be:

- board state is stored on the server
- move legality is validated in PHP
- current visible board is sent to the client
- JavaScript renders the board and user actions
- refresh/reload must rebuild a stable game interface

This should remain true even if the standalone web version uses different architectural patterns.