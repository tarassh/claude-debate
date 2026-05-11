# Example: FPGA vs Tiny Tapeout for a custom AI accelerator

A real `/debate` session — the user wanted to build custom silicon optimized for [V-JEPA2](https://github.com/facebookresearch/jepa) (Meta's video Joint-Embedding Predictive Architecture, a ViT-based self-supervised video model). Two stated goals: (1) learn how to design and build a chip, (2) make it cheap enough to actually deliver.

**Task given to `/debate`:** *whether to build the chip on FPGA or Tiny Tapeout*

Agent A defended FPGA. Agent B defended Tiny Tapeout. Both converged in 3 rounds on a sequenced hybrid neither originally proposed.

---

## 🅰️ Agent A — Round 1 (FPGA opening)

**Position:** Build it on a **Xilinx Kria KV260 Vision AI Starter Kit ($250 street, often $199 on sale)** using the **FINN framework** for quantized transformer inference, with Vitis HLS as the escape hatch for custom kernels.

**Reasoning:**
- RTL via HLS C++, dataflow architecture, BRAM/URAM tiling for ViT attention matrices, AXI interconnect, DDR4 bandwidth budgeting, INT8/INT4 quantization, pipelining. 90% of what taping out an ASIC teaches, minus mask costs.
- Zynq UltraScale+ MPSoC, 1.2M LUTs, 144k DSP slices, 4GB DDR4 → quantized ViT-B/16 V-JEPA2 encoder at 5–30 FPS. At Tiny Tapeout's 130nm/1mm², you cannot fit even a single transformer block.
- $250 + free Vitis/FINN ≈ $300 total. 3–4 months to live-video demo. Same Verilog/HLS as real ASIC. Hundreds of iterations vs one TT shot every 6 months.

**Anticipated objection:** *"FPGA isn't a real chip."* TT's 1mm² 130nm slot fits ~10k gates — a UART, not a V-JEPA2 accelerator. Goal was V-JEPA2, not "a fabricated transistor."

## 🅱️ Agent B — Round 1 (Tiny Tapeout opening)

**Position:** Take a Tiny Tapeout 4×2 tile (~$300 for a ~160µm × 100µm slot on SKY130) and tape out a single bit-serial INT8 multiply-accumulate unit with a tiny shift-register weight buffer — the atomic operation underneath every ViT matmul in V-JEPA2.

**Reasoning:**
- OpenLane/Magic flow teaches what FPGA hides: floorplanning, standard-cell placement, clock tree synthesis, DRC, LVS, antenna checks, pad ring, timing closure against real SKY130 PDK liberty files. TT is *chip design*. FPGA is *logic configuration*.
- Actual packaged QFN die bonded to the TT carrier PCB, mailed ~4–6 months after submission, initials etched in metal layer 5. Non-fungible "I made a chip" moment.
- The MAC unit cell IS the V-JEPA2 connection — every GEMM in every attention head reduces to it. Real pJ/MAC on 130nm is the foundation for any future serious tapeout, unextrapolatable from FPGA LUT utilization.

**Anticipated objection:** *"TT tile is too small to run V-JEPA2."* Goals were chip-building craft and physical artifact, not throughput on a video model. FPGA is a faster simulator; TT is the only sub-$1K path to standing in front of a wafer photo holding your own die.

---

## 🅰️ Agent A — Round 2 (rebuttal)

**Engagement:**
- **Attack:** TT's group submission abstracts away what B says it teaches — pad ring is shared, clock tree provided by harness, top-level integration done by Efabless, DRC/LVS sign-off against pre-validated template. User could run OpenLane on SKY130 TODAY for free, no $300, no 6-month wait.
- **Attack:** pJ/MAC measurement at TT scale is fictional. Shared MPW, shared power pads, no on-die instrumentation. You measure RP2040 harness leakage, not your MAC's switching energy.
- **Attack:** "Atomic operation underneath V-JEPA2" is a category error. ViT performance is bound by attention's O(N²) memory traffic, softmax, LayerNorm, KV-cache dataflow — NOT scalar MAC Fmax. Taping out one MAC teaches the least interesting bottleneck.
- **Defense:** "FPGA is logic config" is marketing. Zynq US+ still has floorplanning (Pblocks), CDC, timing closure (.sdc), BRAM/URAM mapping, DSP58 inference. Transferable skills are identical.
- **Concession:** Non-fungible emotional artifact in holding the die is real — but goal was LEARN, not OWN. Sequence: KV260 first → TT later as $300 capstone once the user knows what unit cell deserves silicon.
- **New ground:** Iteration count is the load-bearing pedagogy variable. KV260 = 50–200 build/measure/fix cycles in 4 months. TT = ONE shot every 6 months, no in-flight debug.

**Status:** CONTINUE — B needs to defend why a unit cell chosen before any V-JEPA2 dataflow analysis is the right thing to commit to silicon.

## 🅱️ Agent B — Round 2 (rebuttal)

**Engagement:**
- **Attack on FINN handwave:** V-JEPA2's released encoder is ViT-L/16 or ViT-H/14, not ViT-B. FINN's transformer support is experimental; chokes on softmax/LayerNorm without hand-written HLS. User spends 3 months wrestling Xilinx-flow lock-in, not chip design.
- **Attack:** A conflates "RTL" with "chip design." Writing Verilog mapped onto pre-fabricated silicon is logic design. Chip design is physical: floorplan, PPA tradeoffs against a real PDK, DRC/LVS, sign-off.
- **Defense:** Concede TT can't run V-JEPA2 — never claimed it would. The MAC is the V-JEPA2 unit cell — every GEMM reduces to it.
- **Defense:** Concede iteration speed partly. But user said "actually deliver" — TT delivers a physical die for $300, once. KV260 delivers a dev board they could have bought anyway. TT die has initials in metal-5.
- **New ground — portfolio:** A KV260 V-JEPA2 demo is one of ~10,000 Xilinx FPGA ML projects on GitHub. A taped-out SKY130 die with measured silicon results is top-1% credential. Opens doors at Tenstorrent, Groq, Etched.
- **New ground — cost honesty:** Vitis HLS license + DDR4 daughtercards + 3–4 months of FINN debugging time isn't free. TT is $300 fixed, OpenLane genuinely free, SKY130 PDK permissively licensed.

**Status:** DONE — A's R1 introduced no new material beyond the throughput-vs-artifact tradeoff already anticipated.

*(Asymmetric — A continued, B done. A's parallel R2 raised three substantive attacks B had not yet addressed. Per the flip rule, B is re-engaged for Round 3.)*

---

## 🅰️ Agent A — Round 3 (convergence)

**Engagement:**
- B's "10,000 Xilinx ML projects" portfolio attack is genre-confused — a working V-JEPA2 demo with measured FPS/W and a custom systolic-array overlay is not interchangeable with a YOLOv5-on-PYNQ tutorial. The differentiator is the workload and microarchitecture, not the substrate.
- Cost honesty cuts the other way too: Vitis HLS is free on KV260 (device-locked since 2022); no daughtercard needed. Real TT hidden cost is the 6-month wait + bring-up board (~$50–150) + logic analyzer the user may not own.
- "Verilog on pre-fab silicon is logic design, not chip design" is a definitional dodge. The honest hierarchy is: full-custom ASIC > MPW shuttle with template > FPGA with floorplanning > pure HLS. TT is one step up from KV260 on physical realism, not a different category.
- Conceded weakness re-attacked: FINN's transformer brittleness is real. Alternative: HLS4ML or hand-written Vitis HLS for the attention block — not pure FINN. Honest target is ViT-B/16 quantized or a distilled V-JEPA2 student.

**Agreement with B:**
- ViT-L/H won't fit KV260; FINN-on-transformers is brittle. Scoped target must be ViT-B/16 quantized or distilled student with hand-written HLS for softmax/LayerNorm.
- TT delivers a non-fungible physical artifact with the user's initials in metal-5. Matters more than I conceded in R2.
- "Top-1% credential" framing has merit specifically for hiring at Tenstorrent/Groq/Etched.
- OpenLane + SKY130 is genuinely free; $300 is a hard ceiling, no license surprises.

**Refined position:** Sequenced hybrid.
- **Phase 1 (months 1–3, ~$280):** KV260 + hand-written Vitis HLS attention + INT8 ViT-B/16 V-JEPA2 student. This is where LEARN happens — 50+ iterations, real memory-bound bottlenecks, transferable RTL/HLS skills.
- **Phase 2 (months 4–9, ~$400 inc. bring-up board):** TT submission of the specific PE identified as the actual bottleneck in Phase 1.

**Status:** DONE — B's portfolio and artifact arguments moved me off pure-KV260; my iteration-count and workload-fit arguments should move B off pure-TT; the sequenced hybrid is the honest synthesis.

## 🅱️ Agent B — Round 3 (convergence)

**Engagement:**
- **Attack on iteration-count-as-pedagogy:** 90% of FPGA recompiles are Vivado synthesis re-runs that teach nothing new after cycle 10. Pedagogy is *novelty-per-cycle*, not cycle count.
- **Defense on shared harness:** Concede partially. A is right that pad ring, top-level CTS, final DRC/LVS are Efabless's job. But the user *does* run OpenLane on their macro: floorplan, placement, local CTS, in-macro DRC, timing closure against real Sky130 liberty. ~70% of the physical-design loop a junior ASIC engineer touches in year one. The $300 commitment is what forces the user to actually *finish* sign-off rather than abandon at "it routes."
- **Defense on fictional pJ/MAC:** Concede fully. A is correct — no on-die current sensors means measured numbers are noise-floor-dominated. **I retract the "real pJ/MAC measurement" claim from Round 1.** Honest reframe: post-layout *simulated* pJ/MAC from OpenSTA on extracted parasitics — which is what real ASIC teams report pre-silicon anyway.
- **Defense on MAC-as-wrong-bottleneck:** A's strongest attack and partially lands. ViT inference IS attention-memory-bound at production scale. But the user is not building a V-JEPA2 *accelerator* — they're learning chip design *toward* one. You can't schedule a dataflow onto a PE you've never built.

**Agreement with A:**
- pJ/MAC measurement on TT silicon is not real — only post-layout extracted simulation is. Retracted.
- ViT bottleneck is attention/memory dataflow, not scalar MAC Fmax. TT doesn't teach the production-relevant bottleneck.
- Iteration speed matters for debugging microarchitecture; TT's 6-month one-shot is genuinely worse for that loop.
- A's sequenced path (FPGA dataflow first, TT capstone second) is more defensible than either pure path alone.
- "Could run OpenLane on a laptop today for free" is literally true and weakens the pedagogical-uniqueness claim.

**Refined position:** TT is no longer the primary recommendation — it's the **capstone after FPGA dataflow work**. ~3–4 months on KV260 doing HLS on a ViT-B subset to learn attention dataflow and the actual V-JEPA2 bottleneck. Then submit a TT tile containing the *one specific PE* the FPGA work proved deserves silicon — with post-layout extracted pJ/MAC from OpenSTA, not measured. Cost: ~$500 total, ~10 months.

**Status:** DONE — A's three attacks substantially landed, I've conceded where they did, and the converged position (sequenced FPGA → TT) is stronger than either original pure stance.

---

## ⚖️ Verdict

**Converged on:** A **sequenced FPGA → Tiny Tapeout hybrid**, not the pure-FPGA-vs-pure-TT binary the question framed. Both agents independently arrived at: Phase 1 = KV260 FPGA work on a quantized V-JEPA2 ViT-B/16 student to learn dataflow and identify the real bottleneck; Phase 2 = a Tiny Tapeout submission of the specific PE that Phase 1 proved deserves silicon, as a capstone for physical-design learning and a portfolio artifact.

**Live disagreement (residual):**
- Whether TT's physical-design experience counts as "real" chip design or is heavily abstracted by the Efabless shared harness — A says one-step-up-from-FPGA, B says ~70% of a junior ASIC engineer's year-one sign-off loop. Philosophical, doesn't change the plan.
- Whether iteration *count* or iteration *novelty-per-cycle* is the right pedagogy metric. Methodological, also doesn't change the plan.

**Recommendation:**
1. **Months 1–4 (~$280):** Kria KV260. Skip FINN's brittle transformer auto-flow — write Vitis HLS by hand for attention, softmax, LayerNorm. Target quantized ViT-B/16 or a distilled V-JEPA2 student. Working video inference at measurable FPS/W. This is where the user learns what the bottleneck actually is.
2. **Months 5–10 (~$400 inc. bring-up board + logic analyzer):** Tiny Tapeout submission of the *one* PE Phase 1 identified as worth silicon (likely a small systolic-MAC array or a softmax approximator). OpenLane → SKY130. Report post-layout pJ/MAC from OpenSTA — don't claim silicon-measured numbers.
3. **Total: ~$500–700, ~10 months. Both goals (learn + deliver) met.**

**What tipped the call:** Agent B's portfolio and physical-artifact arguments moved A off pure-FPGA — owning a die is non-fungible for hiring conversations at silicon startups. Agent A's iteration-count and wrong-bottleneck attacks moved B off pure-TT — taping out a unit cell chosen before any dataflow analysis is silicon committed in ignorance. Neither single path is as strong as the sequence.

**Rounds:** 3 — natural convergence (both `DONE`).
