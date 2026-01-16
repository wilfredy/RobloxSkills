---
name: Roblox Game Design
description: Comprehensive guide for designing successful Roblox games, covering loops, monetization, retention, and social mechanics.
---

# Roblox Game Design Guide

**Version 1.0.0**

> **Target Audience:** AI Agents & Game Designers  
> **Goal:** Optimize game mechanics for maximum Engagement (DAU), Retention (D1/D7/D30), and Monetization (ARPDAU).

---

## Abstract
This skill provides a framework for designing high-performing Roblox experiences. It focuses on the psychological and mechanical aspects of game design specific to the Roblox platform, including "brainrot" trends, simulator loops, and obby progression. It prioritizes data-driven design, mobile-first UX, and aggressive but fair monetization strategies.

---

## Table of Contents
1. [Core Interaction Loop](#1-core-interaction-loop)
2. [Monetization Strategy](#2-monetization-strategy)
3. [First Time User Experience (FTUE)](#3-first-time-user-experience-ftue)
4. [Retention Mechanics](#4-retention-mechanics)
5. [Social Design](#5-social-design)
6. [UI/UX Best Practices](#6-uiux-best-practices)
7. [Live Ops & Analytics](#7-live-ops--analytics)

---

## 1. Core Interaction Loop
The heartbeat of the game. It must be short, satisfying, and repeatable.

### 1.1 The "Short Loop" (Seconds)
*   **Action**: The primary verb (e.g., Click, Jump, Shoot, Collect).
*   **Feedback**: Immediate visual/audio response (e.g., sound effect, particle burst, number goes up).
*   **Roblox Specific**: High frequency is key. "Simulator" style tapping or "Obby" style jumping requires 0-latency feedback on the client.

### 1.2 The "Medium Loop" (Minutes)
*   **Accumulate**: Gather resources from the Short Loop.
*   **Upgrade**: Spend resources to improve the Short Loop (e.g., faster clicking, higher jumping).
*   **Result**: Visible power increase.
*   **Example**: Collect Coins -> Buy Pet -> Collect Coins 2x faster.

### 1.3 The "Long Loop" (Hours/Days)
*   **Unlock**: Access new areas, new worlds, or prestige/rebirth.
*   **Prestige**: Reset progress for a permanent multiplier (Rebirth mechanic).
*   **Content**: New environments to prevent visual fatigue.

---

## 2. Monetization Strategy
Maximize Average Revenue Per Daily Active User (ARPDAU) without alienating free players.

### 2.1 Game Passes (Permanent Upgrades)
*   **Utility**: Auto-clickers, Teleporters, Fast Walk.
*   **Status**: Special Name Tags, Chat Colors.
*   **Capacity**: Double Inventory, Triple Pet Equip.
*   **Pricing**:
    *   Low ($1-2): Starter boosts.
    *   Mid ($5-10): Quality of Life (Auto-hatch).
    *   High ($20+): Massive power-ups (Magic Carpet, VIP).

### 2.2 Developer Products (Consumables)
*   **Currency Packs**: Instant gratification.
*   **Temporary Boosts**: 2x Luck for 15 mins, 2x Coins for 1 hour.
*   **Revives**: Instant respawn at point of death (Crucial for Obbies).

### 2.3 Premium Payouts
*   **Premium Only Areas**: Designated zones providing passive rewards for Premium subscribers.
*   **Premium Benefits**: +20% Coin yield, daily free chest. 
*   **Goal**: Increase time spent by Premium users to maximize payouts.

### 2.4 "Merch" / UGC
*   In-game shops selling UGC items (limited stock creates FOMO).
*   "Mannequins" near spawn wearing purchasable items.

---

## 3. First Time User Experience (FTUE)
The first 60 seconds determine if a player stays.

### 3.1 The "3-Second Rule"
*   Upon spawning, the player must immediately see:
    1.  **Goal**: What do I do? (e.g., "Finish the Obby", "Click to get big").
    2.  **Reward**: What do I get? (e.g., Giant trophy at the end).
    3.  **Input**: How do I do it? (Big "Click Me" button or clear path).

### 3.2 No-Friction Onboarding
*   **Avoid**: Long tutorials, text walls, unskippable cutscenes.
*   **Prefer**: Contextual pointers (Arrow pointing to objective), "Just Play" mechanics.

### 3.3 The First Win
*   Guarantee a "win" or "upgrade" within the first 60 seconds.
*   Example: Give enough currency for the first pet immediately upon joining or after 1 minute of play.

---

## 4. Retention Mechanics
Keep players coming back Day 1, Day 7, Day 30.

### 4.1 Daily Rewards
*   Progressive login bonuses (Day 7 reward should be huge, like a rare pet).
*   Reset streak if missed (Loss Aversion).

### 4.2 Playtime Rewards
*   Free gifts for staying in-game: 5 mins, 10 mins, 30 mins, 1 hour.
*   Keeps Concurrent Users (CCU) high, which improves discovery on the Roblox home page.

### 4.3 FOMO (Fear Of Missing Out)
*   Limited-time eggs/items.
*   "Live" events (countdown timers).

---

## 5. Social Design
Roblox is a social platform. Single-player experiences perform worse than social ones.

### 5.1 Trading
*   Essential for longevity in economy-based games (Simulators, Adopt Me style).
*   Allows value transfer and creates a secondary market.

### 5.2 Social Flexing
*   Leaderboards (Global and Server).
*   Visual cues of power: Size, Particles, Pets, Rank Name tags.
*   When a player spends Robux, announce it in chat or show an effect. It encourages others to spend.

### 5.3 Assessing Others
*   Allow players to inspect others' inventories or setups.

---

## 6. UI/UX Best Practices
Roblox audience is mobile-heavy and young.

### 6.1 Mobile First
*   Buttons must be large enough for thumbs.
*   Avoid cluttering the center of the screen (gameplay area).
*   Test on a phone aspect ratio constantly.

### 6.2 Visual Hierarchy
*   **Primary Action**: Biggest, brightest button (e.g., "Prestige", "Buy").
*   **Secondary**: Menu, Settings (Smaller, in corners).
*   **Currency**: Always visible, usually top right or top left.

### 6.3 Color Theory
*   **Positive**: Green (Buy, Upgrade, Yes).
*   **Negative**: Red (Close, Cancel, Danger).
*   **Premium**: Gold/Purple (Robux items).

---

## 7. Live Ops & Analytics
A game is a service, not a product.

### 7.1 Key Metrics to Track
*   **Retention D1**: % of users who return after 1 day. Target > 15-20%.
*   **Session Time**: Average time spent per login. Target > 10-15 mins.
*   **Conversion Rate**: % of users who spend any Robux. Target > 1-2%.

### 7.2 A/B Testing
*   Test icons/thumbnails (CTR).
*   Test starter prices (Economy balance).
*   Test different FTUE flows to see which retains better.
