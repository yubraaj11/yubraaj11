<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Yubraj Sigdel, AI engineer in Kathmandu. A strip of video frames shows a day passing over the Himalayas, and a playhead keeps the distinct frames and fades the near-duplicates.">
</picture>

### नमस्ते, I'm Yubraj.

I lead the AI team at **Veel Inc.** as a Senior AI/ML Engineer. We build recommendation engines, video intelligence, pricing models and semantic search, and take them from research and system design through to production. I also build open-source tools and train models for Nepali.

**[yubrajsigdel.com.np](https://yubrajsigdel.com.np)** &nbsp;|&nbsp; [LinkedIn](https://www.linkedin.com/in/yubraj-sigdel/) &nbsp;|&nbsp; [Hugging Face](https://huggingface.co/syubraj) &nbsp;|&nbsp; [Kaggle](https://www.kaggle.com/yubraj11) &nbsp;|&nbsp; [yubrajsigdel1@gmail.com](mailto:yubrajsigdel1@gmail.com)

![Profile views](https://komarev.com/ghpvc/?username=yubraaj11&label=Profile%20views&color=477A67&style=flat)

## Open source

### [ffmpeg-mcp](https://github.com/yubraaj11/ffmpeg-mcp)

<img src="assets/demo-ffmpeg.svg" width="100%" alt="A typed request, cut the pauses, add captions, duck the music, turns into edits on a video timeline.">

Edit video by asking for it. An MCP server that gives Claude, Cursor and other AI clients captions, Reels and Shorts formatting, beat-synced cuts and full video production through FFmpeg. [Read the docs](https://yubraaj11.github.io/ffmpeg-mcp/)

[![PyPI version](https://img.shields.io/pypi/v/ffmpeg-mcp-studio?label=PyPI&color=477A67)](https://pypi.org/project/ffmpeg-mcp-studio/)

```bash
uvx ffmpeg-mcp-studio
```

### [tide](https://github.com/yubraaj11/tide)

<img src="assets/demo-tide.svg" width="100%" alt="A job called send_email(42) fails four times, waits longer after each try, then succeeds.">

Background jobs that survive crashes, deploys and memory limits. A Hangfire-style queue for Python on arq and Redis, with retries, cron, continuations and a dashboard. [Read the docs](https://yubraaj11.github.io/tide/)

[![PyPI version](https://img.shields.io/pypi/v/tide-jobs?label=PyPI&color=477A67)](https://pypi.org/project/tide-jobs/)

```bash
uv add tide-jobs
```

### [distant-frames](https://github.com/yubraaj11/distant-frames)

The banner at the top shows the idea: keep the frames that matter in a video and skip the near-duplicates. [Read the docs](https://yubraaj11.github.io/distant-frames/)

[![PyPI version](https://img.shields.io/pypi/v/distant-frames?label=PyPI&color=477A67)](https://pypi.org/project/distant-frames/)

```bash
uv add distant-frames
```

## Teaching models Nepali

<img src="assets/demo-nepali.svg" width="100%" alt="Romanized Nepali words turning into Devanagari script: namaste, dhanyabad, nepal.">

- **[Sentence similarity](https://yubrajsigdel.com.np/projects/nepali-sentence-similarity/)**. Embeddings that place Nepali sentences with the same meaning close together. [Model](https://huggingface.co/syubraj/sentence_similarity_nepali_v2)
- **[Handwritten OCR](https://github.com/yubraaj11/handwritten-document-conversion)**. Reads handwritten Devanagari at about a 9% character error rate. [How it works](https://yubrajsigdel.com.np/blog/post.html?slug=handwritten-devanagari-ocr)
- **[Transliteration](https://huggingface.co/syubraj/romaneng2nep_v3)**. Turns romanized Nepali into Devanagari: namaste → नमस्ते

## What I work with

<table>
  <tr><td><b>Models</b></td><td>PyTorch, TensorFlow, Transformers, Sentence Transformers, OpenCV</td></tr>
  <tr><td><b>LLM apps</b></td><td>LangChain, LlamaIndex, RASA, RAG, agents, fine-tuning</td></tr>
  <tr><td><b>Search</b></td><td>Milvus, ChromaDB, pgvector</td></tr>
  <tr><td><b>Services</b></td><td>Python, FastAPI, Flask, GraphQL, gRPC</td></tr>
  <tr><td><b>Data and infrastructure</b></td><td>Kafka, Redis, PostgreSQL, SQL, Docker</td></tr>
</table>

## Background

- **Veel Inc.**, Senior AI/ML Engineer and Team Lead. I design distributed AI systems on Kafka, gRPC, Redis and GraphQL, and mentor a team of engineers.
- **Vertex Special Technology**, Junior AI Engineer. RAG-based test generation that cut test execution time by about 40%.
- **Fusemachines**, AI Intern, then AI Fellow. Built a Nepali news recommender from scratch as an intern. The fellowship covered end-to-end ML workflows, research paper reviews and deployment planning.
- **FruitPunch AI**, contributor. Annotated Nepali documents for NLP training data.

Building something with AI, or stuck on it? I'm open to collaborations, consulting and good conversations. [Send me an email](mailto:yubrajsigdel1@gmail.com).
