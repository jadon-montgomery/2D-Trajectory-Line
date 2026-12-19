# 2D Trajectory Line

A real-time trajectory prediction and visualization tool for 2D platformer jumps. Godot calculates and draws the player's projected jump arc, assuming forward movement is held for the full duration of the jump.

## Overview

This project renders a prediction line showing where a player character will land mid-jump, based on the game's actual gravity, jump velocity, and horizontal speed values. It's designed to give players (or a level designer testing jump distances) immediate visual feedback on a jump's arc before or during execution.

## Features

- Real-time trajectory calculation using the project's physics values (gravity, jump force, move speed)
- Visual line rendering that updates as the player moves or jumps
- Assumes continuous forward input, showing the maximum-distance arc for a given jump

## How It Works

The trajectory is calculated using standard projectile motion math, sampling the player's position forward in time based on:
- Initial jump velocity (vertical)
- Constant horizontal velocity (assuming forward is held)
- Gravity acceleration applied per physics tick

Each sampled point is plotted to form the visible arc.

## Getting Started

### Prerequisites
- [Godot Engine 4.3](https://godotengine.org/download)

### Running the project
1. Open Godot 4.3
2. Browse and add the project to the project menu
3. Select the 2D Trajectory Line project in the project menu to load it 
