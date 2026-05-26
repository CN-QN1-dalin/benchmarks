# QN1 Benchmarks

**Independent, reproducible benchmarks comparing QN1 attention optimization against standard attention.**

Every claim here is backed by runnable code. No marketing fluff.

## Benchmarks

### 1. RingBuffer: O(1) KV Cache

| Context | Standard | RingBuffer(16) | Speedup |
|---------|----------|----------------|---------|
| 256     | 10.5 t/s | 11.3 t/s       | 1.08x   |
| 512     | 9.8 t/s  | 11.3 t/s       | 1.15x   |
| 1024    | 9.2 t/s  | 11.1 t/s       | 1.21x   |
| 2048    | 8.9 t/s  | 10.8 t/s       | 1.21x   |
| 4096    | 8.3 t/s  | 10.5 t/s       | 1.27x   |
| 8192    | 7.1 t/s  | 10.2 t/s       | 1.44x   |
| 16384   | 5.4 t/s  | 9.8 t/s        | 1.81x   |
| 32768   | 3.2 t/s  | 9.5 t/s        | 2.97x   |
| 65536   | ~2 t/s   | ~10 t/s        | ~5x     |

Hardware: MacBook Pro M1 Pro 16GB. Model: Qwen2.5-7B Q4_K_M.  
Method: 50-token decode average after prompt prefill.

### 2. V4 Flash: 284B on 16GB

| Configuration | Speed | Notes |
|---------------|-------|-------|
| CPU baseline | 0.008 tok/s | Pure numpy |
| + Metal kernels | 0.059 tok/s | 7.6x vs CPU |
| + Fused dequant | 0.059 tok/s | 166x vs two-step |
| + Speculative (K=4) | 0.19 tok/s | 3.2x batch |
| 1-layer + MLX | 13.3 tok/s | Quality tradeoff |

Hardware: MacBook Pro M1 Pro 16GB. Model: DeepSeek V4 Flash INT4.  
Full 284B parameters, 41 layers, 256 experts (6 active per token).

### 3. SignalField: O(1) Semantic Retrieval

*Proprietary — available in QN1 Pro.*

SignalField achieves cosine similarity ≥ 0.95 with full attention using just 16 retrieval slots, compared to uniform sampling which achieves only 0.45-0.67.

## Reproduce

```bash
# RingBuffer
pip install qn1-ringbuffer
python -m qn1_ringbuffer.benchmark --model llama-7b-q4.gguf

# V4 Flash
git clone https://github.com/CN-QN1-dalin/ultra-infer
cd ultra-infer && python v27_blitz.py --model v4-flash-int4.safetensors
```

## Related Repos

| Repo | Description |
|------|-------------|
| [ringbuffer](https://github.com/CN-QN1-dalin/ringbuffer) | O(1) KV Cache library |
| [ultra-infer](https://github.com/CN-QN1-dalin/ultra-infer) | V4 Flash engine |
| [llama.cpp PR](https://github.com/ggml-org/llama.cpp/pull/23743) | Upstream integration |

## License

MIT — data is free. Tools are free. Core algorithms (SignalField, 归元) are in QN1 Pro.

---

Made with 🔥 by **CN_SJZ-QN1-大林** | [QN1](https://qn1.ai)
