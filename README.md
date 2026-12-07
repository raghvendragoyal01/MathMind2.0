# MathMind 2.0 🧠
### A Neuro-Symbolic Architecture for Advanced Mathematical Reasoning

**Project status:** Phase 1 delivered (Perception + Symbolic Verification + CLI) · Phases 2–4 designed and scheduled

---

## 1. Problem Statement

Large language models are fluent at maths but unreliable: they make arithmetic slips, skip steps, and state wrong answers with confidence. Students also face a second barrier before any reasoning starts, because most problems arrive as **images, scanned PDFs or handwriting**, not clean text.

**MathMind 2.0 addresses both problems with a neuro-symbolic pipeline:**

> **Eyes** (Qwen2.5-VL) → **Brain** (DeepSeek-R1 distilled model) → **Calculator** (SymPy) → **Teacher** (Process Reward Model)

The design goal is a system that runs on **consumer hardware (RTX 3050, 4 GB VRAM)**, where each answer is checked by a symbolic engine rather than trusted blindly.

---

## 2. What We Built vs. What Is Planned

| # | Module | Status | Notes |
|---|--------|:------:|-------|
| 1 | Perception Layer (image/PDF → LaTeX) | ✅ Implemented | Qwen2.5-VL-3B-Instruct, 4-bit NF4 quantised |
| 2 | Symbolic Verification (SymPy) | ✅ Implemented | LaTeX parsing, equation solving |
| 3 | CLI Pipeline | ✅ Implemented | Single image, PDF page, batch folder |
| 4 | Cognitive Layer (chain-of-thought reasoning) | 🔄 In progress | DeepSeek-R1-Distill integration |
| 5 | Execution Layer (sandboxed tool-integrated reasoning) | 📐 Designed | Python sandbox + SymPy |
| 6 | GRPO / SFT training loop | 📐 Designed | Unsloth + QLoRA |
| 7 | Process Reward Model (step-level scoring) | 📐 Designed | Sprint 4 |
| 8 | Streamlit UI + FastAPI backend | 📐 Designed | Sprint 4 |

**Legend:** ✅ implemented and runnable · 🔄 under active development · 📐 architecture designed, not yet implemented

---

## 3. System Architecture

```
📸 User Input (Image / PDF / Handwritten Photo)
        ↓
🔵 PERCEPTION LAYER     → Qwen2.5-VL-3B: OCR-free LaTeX extraction        [✅ Implemented]
        ↓
🔍 SYMBOLIC VERIFIER    → SymPy: parse, solve and sanity-check equations  [✅ Implemented]
        ↓
🟣 COGNITIVE LAYER      → DeepSeek-R1-Distill: chain-of-thought reasoning [🔄 In progress]
        ↓
🟢 EXECUTION LAYER      → Python sandbox + SymPy (tool-integrated)        [📐 Designed]
        ↓
🔴 STEP VERIFICATION    → Process Reward Model (per-step scoring)         [📐 Designed]
        ↓
✅ Final Output (LaTeX + worked solution + confidence score)
```

### Design decisions
- **OCR-free extraction:** a vision-language model outputs LaTeX directly, so there is no separate OCR-then-parse stage that can lose structure.
- **Symbolic checking over self-consistency:** SymPy gives a deterministic ground truth for algebra and calculus that an LLM cannot give by itself.
- **4-bit quantisation (NF4):** keeps the vision model well inside a 4 GB GPU budget.

---

## 4. Implemented Features (Phase 1)

- 📸 Reads printed text, handwritten photos, screenshots and diagrams (`--type` hint improves accuracy)
- 📄 PDF support, with page selection
- 📦 Batch processing of a whole folder of problems
- 🧮 SymPy verification of the extracted equations, which can be skipped with `--no-verify`
- 💾 LaTeX export to a `.tex` file
- 🖥️ Rich terminal UI

---

## 5. Folder Structure

```
MathMind2/
├── ocr_engine.py          ← Perception Layer (Qwen2.5-VL-3B)
├── sympy_verifier.py      ← Symbolic Verification (SymPy)
├── math_ocr.py            ← Main CLI entry point
├── requirements.txt       ← Dependencies
└── README.md              ← This file
```

> Planned additions as modules land: `cognitive/`, `training/`, `sandbox/`, `ui/`, `api/`

---

## 6. Setup & Installation

**Requirements:** Python 3.11+, NVIDIA GPU with CUDA 12.1+ (minimum 4 GB VRAM)

```bash
# 1. PyTorch (CUDA)
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu121

# 2. Dependencies
pip install -r requirements.txt

# 3. Verify GPU
python -c "import torch; print('GPU:', torch.cuda.get_device_name(0))"
```

> ⚠️ The first run downloads roughly 6 GB of model weights to `~/.cache/huggingface/`. This happens once.

---

## 7. Usage

```bash
python math_ocr.py image.jpg                              # basic
python math_ocr.py homework.jpg --type handwritten        # handwritten | printed | screenshot | diagram
python math_ocr.py textbook.pdf --page 0                  # PDF page
python math_ocr.py image.jpg --save output.tex            # save LaTeX
python math_ocr.py ./problems/ --batch                    # batch folder
python math_ocr.py image.jpg --no-verify                  # skip SymPy
```

### As a Python library

```python
from ocr_engine import MathOCREngine
from sympy_verifier import verify_latex

engine = MathOCREngine()
engine.load()

result = engine.transcribe("problem.jpg", input_type="printed")
print(result["latex"])

report = verify_latex(result["latex"])
for eq in report.equations:
    if eq.solutions:
        print(f"Solutions: {eq.solutions}")
```

---

## 8. Example Run

<!-- TODO before submitting: replace this block with a REAL screenshot or pasted
     terminal output from your own run (e.g. docs/demo.png). -->

*Add a real screenshot or terminal capture from a demo run here.*

---

## 9. Resource Budget (estimated)

Target hardware: RTX 3050, 4 GB VRAM. *Figures are estimates for the Phase 1 pipeline. Measured values will replace them after profiling.*

| Component | Est. VRAM |
|-----------|----------:|
| Qwen2.5-VL-3B (4-bit) | ~1.8 GB |
| Visual tokens / activations | ~0.2 GB |
| KV cache | ~0.1 GB |
| PyTorch overhead | ~0.4 GB |
| **Total** | **~2.5 GB** |
| **Headroom** | **~1.5 GB** |

---

## 10. Tech Stack

| Component | Technology | Status |
|-----------|------------|:------:|
| Perception | Qwen2.5-VL-3B-Instruct | ✅ In use |
| Quantisation | BitsAndBytes (4-bit NF4) | ✅ In use |
| Verification | SymPy + latex2sympy2 | ✅ In use |
| PDF processing | PyMuPDF (fitz) | ✅ In use |
| CLI / Terminal UI | Click + Rich | ✅ In use |
| Reasoning model | DeepSeek-R1-Distill | 🔄 Integrating |
| Inference server | vLLM + FP8 | 📐 Planned |
| Training | Unsloth + QLoRA + GRPO | 📐 Planned |

---

## 11. Roadmap

### ✅ Sprint 1: MVP (completed)
- Perception Layer (Qwen2.5-VL OCR)
- SymPy verification layer
- CLI pipeline (single / PDF / batch)

### 🔄 Sprint 2: Cognitive Layer (in progress)
- DeepSeek-R1-Distill integration
- Chain-of-thought reasoning with `<think>` trace generation

### 📐 Sprint 3: Training
- QLoRA + Unsloth SFT on OpenR1-Math-220K
- GRPO reinforcement-learning loop
- Reward functions: correctness + format + execution

### 📐 Sprint 4: Full system
- Process Reward Model (PRM)
- Streamlit web UI, FastAPI backend, Docker deployment

---

## 12. Limitations & Future Work

Being upfront about the current boundaries of the project:

- **Reasoning is not yet end-to-end.** The pipeline currently covers *reading* and *symbolic checking*. The step-by-step reasoning layer is the next milestone.
- **Model size vs. hardware.** The 70B DeepSeek-R1-Distill variant cannot run on a 4 GB GPU. The cognitive layer will use a smaller distilled model (e.g. 1.5B or 7B, quantised), and the final choice will be based on measured accuracy and VRAM.
- **Evaluation pending.** We have not yet run a systematic benchmark on OCR accuracy or verification coverage. This is planned alongside Sprint 2.
- **Handwriting and diagrams** are harder than printed text, and accuracy will vary.

---

## 13. Datasets (planned for training)

| Dataset | Size | Purpose |
|---------|------|---------|
| OpenR1-Math-220K | 220K problems | Reasoning traces (DeepSeek-R1 distilled) |
| NuminaMath 1.5 | ~900K problems | Competition maths (AIME, Olympiad) |
| Synthetic TIR | ~5K problems | Tool-integrated reasoning format |

---

## 14. Key Concepts

- **System 2 thinking:** slow, deliberate reasoning with self-correction, as opposed to fast pattern matching
- **Neuro-symbolic AI:** a neural model proposes, a symbolic engine verifies
- **GRPO:** reinforcement learning without a separate critic model
- **TIR (tool-integrated reasoning):** the model writes Python for calculations instead of doing them "in its head"
- **PRM (process reward model):** scores each intermediate reasoning step, not just the final answer
- **QLoRA:** fine-tuning on a 4-bit quantised base model with LoRA adapters

---

## 15. Team & Contributions

<!-- Fill in with real names and what each person actually did. -->

| Member | Role / Contribution |
|--------|---------------------|
| _Name 1_ | _e.g. Perception layer, `ocr_engine.py`_ |
| _Name 2_ | _e.g. SymPy verifier, `sympy_verifier.py`_ |
| _Name 3_ | _e.g. CLI pipeline, testing, documentation_ |
| _Name 4_ | _e.g. Cognitive layer research and integration_ |

---

## 16. License

Apache 2.0

---

## 17. References

1. DeepSeek-AI, "DeepSeek-R1", 2025
2. Qwen Team, "Qwen2.5-VL Technical Report", 2025
3. OpenAI, "Learning to Reason with LLMs" (o1), 2024
4. NuminaMath Team, "NuminaMath 1.5", 2024
5. Unsloth AI, github.com/unslothai/unsloth, 2025
6. HuggingFace, "OpenR1-Math-220K", 2025
7. DeepSeek-AI, "DeepSeek-V3 Technical Report", 2024
