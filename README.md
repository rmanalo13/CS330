# CS-330: Computational Graphics and Visualization

**Author:** Robert Manalo  
**Language & Libraries:** C++, OpenGL, GLFW, GLEW, GLM  

This repository contains my coursework and portfolio projects from **CS-330: Computational Graphics and Visualization**, including an interactive 3D minimalist desk scene rendered with custom Phong lighting and textures, as well as a 2D physics-based collision animation.

---

## 1. How I Approach Designing Software

My design process starts by breaking a complex visual or interactive goal down into smaller, manageable components before writing any code. In computational graphics, that means analyzing a reference scene or animation concept and decomposing it into foundational primitives and clear spatial relationships—for example, breaking an articulating desk lamp down into a flattened cylinder base, an angled cylindrical arm, a spherical pivot joint, and a conical shade, or structuring a 2D animation into a tiered brick layout, a player-controlled paddle, and colliding circles.

When problem-solving, I focus on both visual clarity and user experience. I map out how objects relate to one another in coordinate space, how the user will interact with the environment (such as intuitive WASD/QE camera navigation, mouse look, scroll-wheel speed control, and perspective/orthographic toggling), and how lighting and materials should behave. I also treat design as a series of deliberate trade-offs—such as balancing warm key lighting against cool fill lighting, or dialing down specular color rather than shininess alone so a rustic wood surface looks dry and natural instead of glossy.

---

## 2. How I Approach Developing Programs

I develop programs through **modular structure**, **staged iteration**, and **methodical debugging**:

* **Modular Structure:** Rather than placing all logic inside a single main loop, I separate responsibilities into dedicated classes and focused helper functions—such as `SceneManager` and `ViewManager` in my 3D project (`LoadSceneTextures()`, `DefineObjectMaterials()`, `SetupSceneLights()`, `RenderDeskLamp()`) and `InitBricks()`, `ProcessInput()`, `UpdateWorld()`, and `RenderScene()` in my 2D animation. Parameterizing object renderers and isolating input handling makes the codebase easier to read, test, and reuse.
* **Iterative Development:** I build features in layers so each milestone is working and verifiable before adding complexity. For my 3D scene, I started with basic geometry and transformations, then added camera controls and projection matrices, followed by UV-scaled textures, and finally multi-source Phong lighting and interactive lamp controls.
* **Debugging:** When something looks or behaves unexpectedly, I isolate the root cause rather than guessing. Throughout this course, that meant checking mesh pivot points when shapes misaligned, inspecting `fragmentShader.glsl` to calibrate light and material intensities when surfaces blew out, debouncing keyboard input to prevent unintended key-repeat spawning, and verifying relative file paths and `.dll` dependencies so executables run cleanly outside the IDE.

---

## 3. How Computational Graphics Enhance My Career and Educational Goals

Working with C++ and OpenGL has strengthened my foundation in linear algebra, matrix transformations, modular object-oriented architecture, and how CPU-side application logic communicates with GPU shaders. These skills directly support my educational path in computer science and data, as well as my broader career goals.

In my **Learning & Development (L&D)** and **project management** work, understanding how interactive visual systems are scoped, structured, and built helps me collaborate more effectively with technical teams and design more engaging, interactive training experiences. At the same time, this course has given me practical experience toward **software engineering**, **data visualization**, and **video game programming**—equipping me with the problem-solving habits and low-level graphics knowledge needed to build real-time simulations, 3D visualizations, and interactive applications.
