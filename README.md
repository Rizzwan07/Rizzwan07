<div align="center">

# SK Rizwan

### Generative AI & ML Engineer

I build LLM-powered applications that turn natural language into working software — agentic SQL interfaces, private document retrieval, and AI-assisted 3D design — with Python and FastAPI at the core.

![Focus](https://img.shields.io/badge/Focus-Generative%20AI%20%7C%20LLM%20Engineering-0891b2?style=flat&labelColor=161b22)
![Also](https://img.shields.io/badge/Also-Computer%20Vision%20%7C%20ROS2-7c3aed?style=flat&labelColor=161b22)

[![GitHub](https://img.shields.io/badge/GitHub-Rizzwan07-1f6feb?style=flat&logo=github&logoColor=white&labelColor=161b22)](https://github.com/Rizzwan07)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-skrizwan7-0A66C2?style=flat&logo=linkedin&logoColor=white&labelColor=161b22)](https://www.linkedin.com/in/skrizwan7/)
[![Portfolio](https://img.shields.io/badge/Portfolio-rizzone.tech-0891b2?style=flat&logo=googlechrome&logoColor=white&labelColor=161b22)](https://rizzone.tech)
[![Email](https://img.shields.io/badge/Email-skrizwan1219%40gmail.com-6d28d9?style=flat&logo=gmail&logoColor=white&labelColor=161b22)](mailto:skrizwan1219@gmail.com)

</div>

---

## 01 — About Me

I focus on **Generative AI and Machine Learning engineering**: building LLM-backed workflows with LangChain and LangGraph, grounded Retrieval-Augmented Generation (RAG) pipelines with FAISS and local models through Ollama, and serving them through Python and FastAPI backends.

My projects cover natural-language interfaces to databases, privacy-first multi-document question answering, and AI-generated CAD models. Alongside this primary focus, I work on **Computer Vision** (real-time human pose estimation with OpenCV and MediaPipe) and **Robotics** (ROS 2 autonomous mobile robots, Cartographer SLAM, Nav2, Gazebo simulation, and Fusion 360 CAD design).

I learn by building complete, documented engineering projects — from data layer and model pipeline to the user interface — and iterating on them in public.

---

## 02 — Technical Skills

> Core strengths are listed first; supporting tools are grouped with the areas where I actually use them.

**Programming Languages**

![Python and JavaScript](https://skillicons.dev/icons?i=py,js&height=36)  `SQL`

**Generative AI & Machine Learning**

`LangChain` · `LangGraph` · `Retrieval-Augmented Generation (RAG)` · `FAISS` · `Ollama` · `Local LLMs` · `Vector Embeddings` · `Hugging Face`

**Backend Development**

![FastAPI](https://skillicons.dev/icons?i=fastapi&height=36)  `Python APIs` · `Uvicorn` · `Streamlit`

**Databases**

![PostgreSQL](https://skillicons.dev/icons?i=postgres&height=36)  `PostgreSQL` · `DuckDB` · `FAISS (vector store)`

**Frontend Development**

![React, TypeScript, Tailwind CSS, HTML, CSS, Three.js](https://skillicons.dev/icons?i=react,ts,tailwind,html,css,threejs&height=36)  `Vite` · `Recharts` · `react-three-fiber`

**Robotics & Engineering Tools**

![ROS](https://skillicons.dev/icons?i=ros&height=36)  `ROS 2` · `Gazebo` · `SLAM (Cartographer)` · `Nav2` · `URDF / Xacro` · `Fusion 360` · `CadQuery`

**Core vs. project-based:** Python, FastAPI, PostgreSQL, LangChain / LangGraph, RAG and FAISS are the through-line of my work. React / TypeScript / Three.js, OpenCV / MediaPipe, Streamlit, CadQuery, and the ROS 2 toolchain are applied in specific projects.

---

## 03 — Featured Generative AI Projects

> LLM orchestration, retrieval, and AI-native interfaces — my primary engineering focus.

#### [NLP2SQL](https://github.com/Rizzwan07/nlp2sql) ![Agentic SQL](https://img.shields.io/badge/Agentic%20SQL-0891b2?style=flat&labelColor=161b22)

A natural-language-to-SQL application built around a **LangGraph** agent that converts plain-English questions into validated SQL, executes them against **DuckDB / PostgreSQL**, and returns answers with data tables and auto-selected charts (bar, line, pie, radar, scatter). Includes a **FastAPI** backend with multi-provider LLM fallback and a **React + TypeScript** frontend with query history.

`Python` · `LangGraph` · `LangChain` · `FastAPI` · `DuckDB` · `PostgreSQL` · `React` · `TypeScript` · `Tailwind CSS` · `Recharts`

#### [DocQuery — Multi-PDF RAG](https://github.com/Rizzwan07/DocQuery-Multi-PDF-RAG-with-Local-LLM-FAISS) ![Local RAG](https://img.shields.io/badge/Local%20RAG-0891b2?style=flat&labelColor=161b22)

A privacy-first, fully local multi-PDF question-answering engine. Uses **Hugging Face** sentence embeddings with **FAISS** and SHA-256 fingerprinted index caching, generates three alternative search queries to improve retrieval recall, filters low-confidence chunks by distance threshold, and streams source-cited answers from **Ollama (`qwen2.5-coder:7b`)** through a **Streamlit** interface.

`Python` · `LangChain` · `FAISS` · `Ollama` · `Hugging Face` · `Streamlit`

#### [Summarizer-Ai](https://github.com/Rizzwan07/Summarizer-Ai) ![Voice and RAG](https://img.shields.io/badge/Voice%20%2B%20RAG-0891b2?style=flat&labelColor=161b22)

A multi-PDF Q&A application with **voice input** and local LLM generation. Embeds selected documents with `sentence-transformers`, retrieves context via **FAISS**, applies fuzzy matching (`rapidfuzz`) to correct misheard document names, and answers using **Ollama (`gemma3`)** — with no cloud API dependency.

`Python` · `FAISS` · `sentence-transformers` · `Ollama` · `Streamlit` · `SpeechRecognition`

#### [CADGen](https://github.com/Rizzwan07/CADGen) ![Text to CAD](https://img.shields.io/badge/Text%20to%20CAD-0891b2?style=flat&labelColor=161b22)

An AI-powered text-to-CAD generator: describe a mechanical part in plain English and receive a downloadable **STEP / STL / DXF** model generated with **CadQuery**, along with a live 3D preview and up to three iterative prompt-based edits per design.

`Python` · `FastAPI` · `LangChain` · `CadQuery` · `React` · `TypeScript` · `Three.js` · `react-three-fiber`

---

## 04 — Machine Learning & Computer Vision

#### [Pose Estimation Using Computer Vision](https://github.com/Rizzwan07/Pose-estimation-using-CV) ![Computer Vision](https://img.shields.io/badge/Computer%20Vision-7c3aed?style=flat&labelColor=161b22)

A real-time **computer vision squat counter** using **MediaPipe Pose** and **OpenCV** over a webcam stream. Extracts left hip, knee, and ankle landmarks, computes the knee joint angle per frame, applies threshold-based depth classification (valid depth 65°–90°, standing above 160°), counts valid repetitions, and streams an annotated MJPEG feed with live feedback to a **Flask** browser dashboard.

`Python` · `OpenCV` · `MediaPipe` · `NumPy` · `Flask`

---

## 05 — Robotics & Autonomous Systems

> An additional engineering specialization that complements my primary AI/ML work.

#### [ROSBOT](https://github.com/Rizzwan07/ROSBOT) ![ROS 2 and AMR](https://img.shields.io/badge/ROS%202%20%7C%20AMR-0f766e?style=flat&labelColor=161b22)

A **ROS 2** autonomous mobile robot repository containing two complete systems: a physical differential-drive AMR (`ros2_amr`, 7 packages) with an LD19 LiDAR C++ driver, **Cartographer SLAM**, **Nav2** planning and waypoint following, URDF/Xacro robot description, and Raspberry Pi GPIO/PWM motor firmware; plus a **Gazebo Sim** package (`rosbotvem`) with URDF/Xacro and STL meshes, DiffDrive and GPU LiDAR plugins, and `ros_gz_bridge`. Includes CAD and simulation documentation.

`ROS 2` · `Nav2` · `Cartographer SLAM` · `Gazebo` · `URDF / Xacro` · `C++` · `Python`

#### [RizzBot](https://github.com/Rizzwan07/RizzBot) ![CAD and Fabrication](https://img.shields.io/badge/CAD%20%7C%20Fabrication-0f766e?style=flat&labelColor=161b22)

A line-following robot chassis designed in **Autodesk Fusion 360**, including a 3D-printable `STL` export plus `.f3d` source and design-iteration files with 2D sketches that can be exported to DXF for laser cutting.

`Fusion 360` · `CAD` · `3D Printing` · `DXF`

---

## 06 — GitHub Activity

<div align="center">

[![GitHub Stats](https://github-readme-stats.vercel.app/api?username=Rizzwan07&show_icons=true&hide_rank=true&hide_border=true&theme=tokyonight)](https://github.com/Rizzwan07)

[![Most Used Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Rizzwan07&layout=compact&hide_border=true&theme=tokyonight)](https://github.com/Rizzwan07?tab=repositories)

</div>

---

## 07 — Connect With Me

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-Rizzwan07-1f6feb?style=flat&logo=github&logoColor=white&labelColor=161b22)](https://github.com/Rizzwan07)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-skrizwan7-0A66C2?style=flat&logo=linkedin&logoColor=white&labelColor=161b22)](https://www.linkedin.com/in/skrizwan7/)
[![Portfolio](https://img.shields.io/badge/Portfolio-rizzone.tech-0891b2?style=flat&logo=googlechrome&logoColor=white&labelColor=161b22)](https://rizzone.tech)
[![Email](https://img.shields.io/badge/Email-skrizwan1219%40gmail.com-6d28d9?style=flat&logo=gmail&logoColor=white&labelColor=161b22)](mailto:skrizwan1219@gmail.com)

</div>
