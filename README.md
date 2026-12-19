# Philippe Aprahamian

Software Engineer II at SAP in Montreal. I build full-stack products (React, TypeScript, Java/Spring) and AI tooling for engineering teams. On my own time I fine-tune vision-language-action models on a robot arm I built.

- B.Eng. Software Engineering, McGill University (3.84 CGPA, Distinction)
- M.S. Computer Science (Machine Learning), Georgia Tech: part-time and online, starting Jan 2027
- English, French, Arabic

## What I'm working on

### SO-100 robot arm: VLA fine-tuning and sim-to-real

PyTorch · LeRobot · π0.5 · JEPA-WAM · MuJoCo · Isaac Lab

- Built an SO-100 arm and recorded 70 teleoperated demonstrations of "pick the cube and put it in the bowl", published as a [LeRobot dataset](https://huggingface.co/datasets/philippeapra/so100_cube_bowl_20261126_232602).
- Fine-tuned the π0.5 vision-language-action model with LoRA on those demonstrations and ran it on the real arm: [video](https://huggingface.co/datasets/philippeapra/so100_cube_bowl_20261126_232602/resolve/main/media/pi05_rollout_real_arm.mp4).
- Built a digital twin of the arm in NVIDIA Isaac Lab and a MuJoCo bench, and fine-tuned JEPA-WAM on scripted grasps with recovery perturbations.

### ShopOn: swipe-based shopping app

Team of 2 · TypeScript · React Native (Expo) · Node.js · PostgreSQL · pgvector

- A pgvector recommender on FashionSigLIP image embeddings: taste clusters, nearest-neighbor retrieval, MMR re-ranking and exploration slots. The feed learns from every swipe.
- An Expo React Native swipe deck, Google and Apple sign-in, an Express/Prisma API with OpenAPI docs, Jest tests and GitLab CI.

### Benchmark for LLM code generation (McGill capstone)

Python · pytest · Umple · Ecore

- A capstone and research project: a benchmark that measures how well AI coding agents implement applications from domain models and specifications, with 320 experiments across four agentic coding tools (Claude Code, Codex, GitHub Copilot, Cursor).

## Experience

- **SAP**, Software Engineer II (May 2026 – present): the Order Management System UI (React, TypeScript, Nx, RTK Query) and Claude Code tooling for the team.
- **SAP**, Full Stack Software Developer, co-op (Feb 2025 – Apr 2026): the Return Order Service (Java, Spring WebFlux, Kafka, OData, React).
- **Ericsson**, Full Stack Software Developer, co-op (May 2024 – Dec 2024): Product Lifecycle Management (Java, Spring, Angular).
- **Paymob**, Software Developer, co-op (May 2023 – Aug 2023): FinTech features with Python, Django and PostgreSQL.

## Earlier coursework

- [Sport+](https://github.com/philippeapra/SportPlus): sport-center management web app (Java, Spring Boot, React).
- [AssetPlus](https://github.com/philippeapra/AssetPlus): hotel asset management app (Java, JavaFX, Umple).

## Contact

- Email: [philippekaprahamian@gmail.com](mailto:philippekaprahamian@gmail.com)
- LinkedIn: [Philippe Aprahamian](https://www.linkedin.com/in/philippe-aprahamian-06ab63235/)
