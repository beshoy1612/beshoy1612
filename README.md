# Hi, I'm Beshoy Karam 👋

AI engineer and Computer Science student at Ain Shams University. I build AI systems end to end: retrieval pipelines, multi-agent apps, and fine-tuned speech and code models. I like projects where there is a number to improve, so I test each version against the last one before trusting it.

[LinkedIn](https://www.linkedin.com/in/beshoy-karam) · [Hugging Face](https://huggingface.co/beshoy1612)

## Projects

### Whisper small for Egyptian Arabic
Fine-tuned OpenAI Whisper small for Egyptian Arabic speech recognition, since the base model struggles with dialect. Three versions published; the latest reaches **21.5% WER** and **7.33% CER** on a held-out test set.
Python, Hugging Face Transformers · [Models](https://huggingface.co/beshoy1612)

### Multi-Modal RAG
Document question answering over PDF, DOCX, PPTX and TXT files: parsing, chunking, dense search in Qdrant, BM25, Reciprocal Rank Fusion and a reranker. FastAPI and PostgreSQL backend, Docker Compose with Nginx, Prometheus and Grafana. Still in development, with the hybrid pipeline, cited answers and evaluation being added.
[Repo](https://github.com/beshoy1612/Multi_Model_RAG)

### AI Job Hunter (CrewAI)
Multi-agent system that reads a CV, GitHub and LinkedIn, searches job boards, verifies each listing, scores the fit and sends the best matches to Telegram or WhatsApp.
CrewAI, Tavily, ScrapeGraphAI, Pydantic · [Repo](https://github.com/beshoy1612/Job_Hunter_Agent_crew)

### Research Agent (LangGraph)
Research assistant that builds a team of analyst personas, pauses for human approval, then has each analyst interview an expert backed by live web search and write a report section.
LangGraph, LangChain, Gemini, Tavily · [Repo](https://github.com/beshoy1612/Research_Agent_LangGraph)

### DeepSeek-Coder fine-tune for code optimization
LoRA fine-tune of `deepseek-coder-1.3b-instruct` on performance-improving edits, to teach a small model to make code faster. Benchmark against the base model is in progress.
[Model](https://huggingface.co/beshoy1612/deepseek-coder-code-optimization)

## More projects

- [Models-From-Scratch](https://github.com/beshoy1612/Models-From-Scratch): KNN, linear and logistic regression, SVM and gradient descent variants, implemented from scratch
- [Multi-Agent-AI-Systems-Crew_ai-](https://github.com/beshoy1612/Multi-Agent-AI-Systems-Crew_ai-): CrewAI purchasing system that searches, compares prices and recommends
- [summer-training-project-applai-](https://github.com/beshoy1612/summer-training-project-applai-): loan approval prediction with five models, SMOTE and ROC-AUC
- [Elevoo-Tasks](https://github.com/beshoy1612/Elevoo-Tasks): student performance, customer segmentation, forest cover and loan approval models
- [Operating-System-Projects](https://github.com/beshoy1612/Operating-System-Projects): educational OS in C with memory management, CPU scheduling and page replacement
- [gym-padel-mangement-system](https://github.com/beshoy1612/gym-padel-mangement-system): C++ gym membership and court booking system
- [Library-Management-System-OOP](https://github.com/beshoy1612/Library-Management-System-OOP): object-oriented library catalog in Java

## Tech stack

**Languages:** Python, C++, C, Java, SQL
**AI and ML:** PyTorch, scikit-learn, Hugging Face Transformers, LoRA fine-tuning, Whisper, RAG, CrewAI, LangGraph, LangChain
**Backend and data:** FastAPI, PostgreSQL, SQLAlchemy, Alembic, Qdrant, pandas
**Tools:** Git, Docker, Docker Compose, Nginx, Prometheus, Grafana

## Contact

Reach me on [LinkedIn](https://www.linkedin.com/in/beshoy-karam). I'm happy to talk about any of these projects.
