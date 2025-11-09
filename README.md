# gpu_computing_compat

**gpu_computing_compat** is an R-based project to simplify GPU computing setup.  
The goal is to let users select their GPU, programming language, and preferred framework, and automatically generate a working **Dockerfile** ready for GPU-accelerated development.

---

## 🎯 Objective

To build an app that removes the complexity of configuring CUDA, frameworks, and dependencies manually, by producing valid Docker configurations for any supported combination.

---

## 🧩 Core Components

- **Compatibility database**: maps GPUs to CUDA versions, frameworks, and languages  
- **Dockerfile generator**: creates container specs dynamically  
- **User interface**: simple input form (web or Shiny app) to select GPU, language, and framework  

---

## 🔧 Tech Stack

- **Language:** R  
- **UI:** Shiny (planned)  
- **Data:** JSON or internal R data frame  
- **Containerization:** Docker  

---

## 🗺️ Current Phase

Project planning and data model design for GPU–language–framework compatibility.

---

## 🤝 Contributions

Contributions and ideas are welcome, especially regarding compatibility data, Docker templates, and framework support.
