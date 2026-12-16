# Unity Performance Profiler

![Unity Runtime Profiler Overlay](https://img.shields.io/badge/type-Unity%20runtime%20profiler-blue) ![C# and Unity](https://img.shields.io/badge/tech-C%23%20%2F%20Unity-black) ![Project Status: Active](https://img.shields.io/badge/status-active-green)

**Unity Performance Profiler** is a lightweight runtime profiler overlay for Unity that tracks FPS, frame time, memory allocation, garbage collection (GC) spikes, draw calls, and rendered object counts during development builds with minimal overhead. Project page: [aybarsbarut.com](https://www.aybarsbarut.com/projects/unity-performance-profiler).

**Türkçe Özet:** Unity geliştirme derlemelerinde FPS, bellek tahsisi, Garbage Collection (GC) sıçramaları ve draw call metriklerini düşük ek yükle izleyen hafif çalışma zamanı performans arayüzüdür.

Designed for Unity developers, QA testers, VR/mobile teams, and anyone who needs quick runtime performance visibility without opening the full Unity Profiler.

## Features

- Real-time FPS display in the game view.
- Memory usage including allocated, reserved, and Mono heap data.
- Garbage Collector information for spotting allocation problems.
- Draw call and rendered object counters.
- Simple overlay UI for fast debugging.
- Designed to stay active only in development/debug workflows.

## Installation

Copy `SimpleProfiler.cs` or `AdvancedVRProfiler.cs` into your Unity project and attach the script to an empty GameObject.

## Usage

Enter Play Mode or run a development build. The profiler overlay appears in the configured screen position and reports runtime stats.

## Repository

[View on GitHub](https://github.com/AybarsBarut/Unity-Performance-Profiler)
