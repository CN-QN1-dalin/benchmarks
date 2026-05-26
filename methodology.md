# Benchmark Methodology

## RingBuffer Speed Test

1. Load GGUF model via llama.cpp
2. Prefill with N tokens of prompt
3. Decode 50 tokens, measure wall-clock time
4. Repeat: with and without RingBuffer (window=16)
5. Report tokens/second

All tests on MacBook Pro M1 Pro 16GB, macOS 15, Metal enabled.

## V4 Flash Performance

1. Load DeepSeek V4 Flash INT4 weights
2. Prefill 4-token prompt
3. Decode N tokens, measure wall-clock time
4. Repeat with different optimization levels
5. Report tokens/second

Memory measured via `vm_stat` before/after model load.

## Statistical Rigor

- 3 runs per configuration
- Median reported (not mean — outliers skew)
- Warm-up discarded (first 2 decodes)
- Background processes killed before each run
