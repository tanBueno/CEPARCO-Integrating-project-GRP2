# CEPARCO-Integrating-project-GRP2

Google Colab: https://colab.research.google.com/drive/1i5dJi1BuCl-6fsyGmwBvvDvSCtzewb6k?usp=sharing

Dataset: https://drive.google.com/drive/folders/1qaY8yQJHypNpmHhxHl3clelSWTlreXOG?usp=sharing

## FINAL REPORT MILESTONE

Final Report Video: https://drive.google.com/file/d/1NqbXrfmi4tx9V0eCw1OQHvsxE3H78xHm/view?usp=sharing 

A parallelized Wordle entropy solver implemented in C++ (CPU sequential) and CUDA (GPU parallel) that plays a full game, ranks candidate guesses by Shannon entropy across 243 feedback patterns, validates GPU output against CPU reference calculations, and benchmarks per-turn speedups.

## Project Update

- **Full Game Loop:** Enter the hidden answer once; on each turn, the solver displays the top 10 guesses by entropy, reads a 5-letter guess, prints its feedback colors, and filters the candidate pool to answers matching those colors.
- **Dynamic Candidate Sizing:** Candidate filtering runs on the CPU each turn. As the candidate list shrinks, the GPU kernel dynamically uses the remaining candidate count instead of a fixed `2,309`.
- **Per-Turn Benchmarking:** Every turn is timed independently by running the entropy calculation **30 times** on that turn's remaining candidates and recording the `min`, `max`, and `avg` execution times.
  - **C++ (CPU):** Timed using `clock()`.
  - **CUDA (GPU):** Timed using CUDA events around each kernel launch.
  - User input, candidate filtering, and console output are excluded from timing.
- **Automated Speedup & Reproducibility:** The CUDA program reads the C++ per-turn averages and outputs speedup per turn. Two fixed game files (`game_shire.txt` and `game_moist.txt`) feed identical inputs to both implementations.
- **No CPU Fallback:** Although planned in the initial proposal, CPU fallback was not implemented because benchmark results showed the GPU outperforms the CPU on every turn—even with only 1 possible answer remaining.

---

## Input, Process, and Output

| Stage | Details |
| :--- | :--- |
| **Input** | `allowed_words.txt` (12,953 allowed guesses), `possible_words.txt` (2,309 possible answers), the hidden answer, and one 5-letter guess per turn (interactive input or via a fixed game file). |
| **Process (CPU)** | Loads word lists and inputs, computes color feedback for each guess, filters candidate answers, ranks the top 10 guesses, and validates GPU outputs. |
| **Process (GPU)** | Evaluates all 12,953 guesses against remaining candidate answers, tallies counts across 243 color patterns, and computes each guess's entropy. |
| **Output** | **Per turn:** Top 10 guesses and entropies, guess color pattern, remaining answer count, GPU error counts, and turn timing.<br>**End of game:** Per-turn timing table and CPU vs. GPU speedup table. |

---

## Design Methodology

1. **Data Initialization:** Loads 12,953 allowed guesses and 2,309 possible answers, initializing the candidate list with all possible answers.
2. **Entropy Computation:** Compares each allowed guess against all remaining candidates to compute feedback patterns, aggregates them into 243-bin histograms, and calculates information entropy. Higher-entropy guesses eliminate more candidates on average.
3. **Sequential vs. Parallel Implementation:**
   - **CPU:** Sequentially iterates over each allowed guess and remaining candidate answer.
   - **CUDA:** Distributes entropy computations across GPU blocks and threads, leveraging shared memory and thread synchronization to construct the 243-bin feedback histograms efficiently.
4. **Candidate Filtering & Evaluation:** Filters the candidate pool after each guess for up to 6 turns. Both CPU and GPU implementations are benchmarked over 30 iterations per turn, with GPU outputs checked against CPU reference values for correctness.

---

## Testing & Validation Methodology

- **Exact & Tolerance Verification:** Every turn, the CPU recomputes the GPU's work and verifies:
  - Histogram counts match **exactly** (`0` histogram errors across all turns and runs).
  - Entropies match within `0.0001` absolute error and `0.00001` relative error (`0` entropy errors across all turns and runs).
- **Ranking Consistency:** Both C++ and CUDA versions produce the exact same top 10 guesses on every turn.
- **Reproducible Benchmarks:** Fixed game files ensure deterministic runs. The CUDA program verifies that the remaining candidate count matches the C++ run before reporting speedup, printing `"CPU and GPU games differ"` if a mismatch occurs.

  <img width="787" height="406" alt="image" src="https://github.com/user-attachments/assets/a5233e9d-d62a-4588-8cc5-3137e7fc0278" />

- **Edge Cases Tested:**
  - Hidden answer not in `possible_words.txt` (re-prompts user).
  - Guess not 5 letters or not in `allowed_words.txt` (re-prompts user).
  - End of input (prints summary tables cleanly).
  - Winning feedback `'ggggg'` (ends the game).
  - Candidate count never reaches `0`, since the hidden answer always matches its own feedback pattern.

---

## Benchmark Results

### 242 bin histogram error and entropy error shown in every turn For Shire Game
<img width="1240" height="583" alt="image" src="https://github.com/user-attachments/assets/a386c797-beab-4cbb-826b-f58d0dc3f361" />
<img width="1207" height="608" alt="image" src="https://github.com/user-attachments/assets/d5b65e32-e58c-4a73-974d-89222b8b9b4c" />
<img width="1222" height="627" alt="image" src="https://github.com/user-attachments/assets/96ea6e96-b63e-442f-a30e-753ccc757b67" />

### CPU per-turn Min, Max, Avg Timings For Shire Game
<img width="1218" height="252" alt="image" src="https://github.com/user-attachments/assets/06f38018-31b8-4a5f-83c9-db20257b34b7" />

### GPU times Min, Max, Avg and Speed ups per turn For Shire Game
<img width="1143" height="511" alt="image" src="https://github.com/user-attachments/assets/8b55b56a-2479-4b6b-900a-c09b011393a6" />


### CPU Per-Turn Timings & Speedup (`game_shire.txt` and `game_moist.txt`)

| Game | Turn | Possible Answers | CPU Min (ms) | CPU Max (ms) | CPU Avg (ms) | GPU Min (ms) | GPU Max (ms) | GPU Avg (ms) | Speedup |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `shire` | 1 | 2,309 | 1381.039 | 1820.406 | 1482.431 | 3.043 | 5.138 | 3.311 | **447.75x** |
| `shire` | 2 | 39 | 26.397 | 37.626 | 29.612 | 2.314 | 5.661 | 2.428 | **12.20x** |
| `shire` | 3 | 1 | 1382.157* | 4.103 | 3.172 | 1.244 | 4.475 | 1.355 | **2.34x** |
| `moist` | 1 | 2,309 | 1382.157 | 1833.973 | 1474.717 | 2.857 | 3.745 | 2.914 | **506.15x** |
| `moist` | 2 | 263 | 155.402 | 218.464 | 182.318 | 2.809 | 6.369 | 2.932 | **62.18x** |
| `moist` | 3 | 5 | 5.430 | 6.375 | 5.676 | 1.272 | 4.746 | 1.393 | **4.07x** |


### Total Game Averages (3 Turns)

| Game | CPU Avg Total (ms) | GPU Avg Total (ms) | Overall Speedup |
| :--- | :---: | :---: | :---: |
| **Shire** (3 turns) | 1515.215 | 7.094 | **213.60x** |
| **Moist** (3 turns) | 1662.710 | 7.238 | **229.71x** |

---

## Nsight Systems (`nsys`) Profiling (`game_shire.txt`)

Because `nsys` aggregates all kernel launches across an entire game into a single summary, `entropyKernel` is profiled across **90 total invocations** (3 turns × 30 iterations).

<img width="1661" height="756" alt="image" src="https://github.com/user-attachments/assets/fa28ce78-78c8-406d-aa7a-6405b1e92c48" />

### Average Per-Launch Comparison (`nsys`)

| Scope | CPU Avg (`CPU Total / 3`) | GPU Avg | Speedup |
| :--- | :---: | :---: | :---: |
| **Kernel Only** | 505.072 ms | 2.267 ms | **222.79x** |
| **Kernel + Transfers** | 505.072 ms (no transfer) | 2.334 ms (`(Kernel + D2H + H2D) / 90`) | **216.36x** |

### Key CUDA Operations Breakdown

| Operation | Count | Total Time / Size | Notes |
| :--- | :---: | :---: | :--- |
| `entropyKernel` | 90 (3 turns × 30 loops) | 204.04 ms (97.1% GPU time) | Avg: 2.267 ms, Min: 1.258 ms, Max: 6.256 ms |
| Host-to-Device (`Unified`) | 396 | 25.485 MB / 3.125 ms (1.5%) | Small unified memory page migrations |
| Device-to-Host (`Unified`) | 27 | 38.105 MB / 2.934 ms (1.4%) | Driven primarily by histogram validation copies |
| `cudaMallocManaged` | 4 | 206.24 ms (49.3% API time) | Almost entirely incurred on the first call (GPU startup) |


---

## Key Insights (AHA Moments)

- **Speedup Varies Dramatically by Turn:** Turn 1 evaluates 12,953 x 2,309 ~= 30 million pattern checks, while Turn 3 may evaluate as few as 12,953 x 1. GPU runtime only drops from ~3 ms to ~1.3 ms because the kernel still launches 12,953 blocks of 256 threads, leaving most threads idle when only 1–5 candidates remain.
- **Why CPU Fallback Was Unnecessary:** Even with 1 remaining candidate, the CPU still scores all 12,953 guesses and sums 243 histogram bins per guess (~3–6 ms), keeping the GPU faster on every turn.
- **CUDA Events vs. `nsys`:** Because `nsys` combines every turn's kernel launches into a single row, in-code CUDA events were required for accurate per-turn timing, while `nsys` remained essential for exposing unified memory transfer behavior.
- **Histograms Dominate Memory Traffic:** The 243-bin histograms (~12.6 MB) dwarf the filtered candidate list (at most 11.5 KB). Only entropies are required to rank guesses; histograms are transferred back to the host strictly for CPU error validation.
- **Pure Entropy Optimizes Information Gain, Not Direct Guessing:** On of the games tested before with user input as hidden word being audio. On Turn 2 of the `audio` game, the solver recommended `manul` which is not in `possible_words.txt` because it optimally partitioned the 33 remaining answers down to a single guaranteed candidate.

---

## Known Limitations

- **No CPU Fallback:** Not implemented since GPU execution remained faster across all turns.
- **Tie-Breaking at 1 Candidate:** When only 1 answer remains, every guess yields `0` bits of entropy, causing the top 10 list to display the first 10 words alphabetically (the solver prints the sole remaining answer underneath).
- **GPU Max-Time Spikes:** Maximum GPU runtimes can be noticeably higher than minimums due to GPU startup overhead and Google Colab noise; 30-run averages are used for speedup comparisons.
- **Redundant Unified Memory Migrations:** Prefetching histograms to the CPU for validation every turn forces them to migrate back to the GPU on the next kernel launch, appearing as numerous small Host-to-Device transfers in `nsys`.


## AI DECLARATION (Final milestone):
We used AI tools as an assistant during the final milestone. They helped us revise parts of the code, the game loop and the candidate filtering. They also helped us format the README, write the nsys commands, and understand the profiler output.
## ========================================

# MID REPORT MILESTONE

Mid report video: https://drive.google.com/file/d/1bKZM1zmaybWdcV4VPbsrDnWKxVZlKxJd/view?usp=sharing

## Update
- We built a C++ baseline and a CUDA version that rank all 12,953 guesses by entropy for the first turn.
-  Implemented the pattern check, a 243-bin shared-memory histogram per guess (atomicAdd), and a block reduction for the entropy on the GPU.
-  The word lists have 12,953 guesses and 2,309 secrets, not 12,972 and 2,315 as in the proposal.
-  Addressing feedback on repeated letters: green first, then yellow only for unused copies
-  Addressing feedback on deterministic selection: alphabetical order and word replaces best if better by more
  then 0.000001. tie always occurs when the alphabetically first word.
-  Addressing feedback on candidate-set edge cases: at turn 1, the top 10 entropy is displayed, so in turn 2 will be when user input will be required for a guess, this will be planned for final report with the filtering edge cases.

## Results
- CPU time min, max, avg over 30 runs. Top 10 first guesses ranked by entropy
<img width="683" height="222" alt="image" src="https://github.com/user-attachments/assets/7732d9de-0d1e-4b4a-9f8e-d43c8507654f" />


- GPU Histogram Error count and Entropy error count, and Top 10 first guesses
<img width="327" height="297" alt="image" src="https://github.com/user-attachments/assets/ff678673-2794-4b10-abbc-b384c88c3a36" />


- NSYS PROFILE
<img width="1331" height="610" alt="image" src="https://github.com/user-attachments/assets/ef1b21a6-216f-403c-ba66-45f2c3016916" />


- The CPU redoes the same work and compares it with what the GPU gave, histogram counts are whole numbers, so they must match exactly, and entropies can differ in the last digits, so we allow an absolute tolerance of 0.0001 and a relative tolerance of 0.00001. The results show for the GPU, 0 histogram errors and entropy errors, and same top 10 as with the CPU.
- CPU on 30 runs had a min of 1382.51 ms, max of 1821.898 ms, and an average of 1485.4661 ms.
- GPU kernel on 30 runs had a min of  4.262 ms, max of 4.826 ms, and an average of 4.526 ms.

- Speedups:
<img width="792" height="177" alt="image" src="https://github.com/user-attachments/assets/3632594e-77d0-4b47-9445-3e2557659bd3" />

## Plans for final Report
- Complete solver loop that has user guesses
- Add candidate filtering
- Add CPU fallback at a certain threshold from measured turns. Relevant when candidates are already a small pool of choices

# AI Declaration
We used AI to help clean up our GitHub markdown formatting, figure out the CLI syntax for nsys, and make sense of unfamiliar profiling metrics in the output. It also helped us track down a few unexpected bugs and mistyped variable names when writing the C++ and CUDA implementation. Everything else, including the core C/CUDA logic, kernel implementation, and performance analysis speedup, was done and handled by the team.

# Video pitch link
https://drive.google.com/file/d/1U2MF64K19MUbimjEvoSpS-VywXhaIDcU/view?usp=sharing


# Revision
Topic switched from image Gaussian Blur to Wordle Information Entropy Solver

## 0.) Abstract of your proposed project

This project implements a high-performance Wordle solver by parallelizing Shannon entropy calculations. Existing sequential CPU implementations C++ often face performance bottlenecks due to nested loops iterating through large word lists. Our project utilizes SIMT architecture via CUDA to evaluate a guess and find word combinations across thousands of warps. We assign a thread block to each guess, where threads evaluate feedback combinations and tally results into a 243-bin (3^5) histogram using shared memory and operations. A parallel reduction will compute the Shannon entropy to determine the guess with the information gained. The CPU handles sequential operations, including word list loading, user input processing, and memory coordination between the host and device. Using Google Colab’s NVIDIA Tesla T4 cloud GPUs, we will develop a system in C++ and utilize Github for version control. The outputs are a ranked list of optimal next guesses, a benchmark comparing CPU and CUDA execution time across roughly 30 million evaluations, and verification logs confirming that GPU entropy matches the CPU baseline within an absolute tolerance of 1x10^-4 and a relative tolerance of 1x10^-5. 


## 1.) Description of your proposed project

## a. What are the inputs to your project? 

- Secret Word List (Ns=2,315): Contiguous array of 5-letter string arrays representing valid hidden answers.

- Guess Word List (Ng=12,972): Contiguous array of all valid 5-letter words allowed as guesses.

- Game State Constraints: Current feedback bitmasks (Green, Yellow, Gray) supplied dynamically by the user after each turn to filter the remaining active search space. In the game, green means the secret word has this letter and is in the right position, yellow means the letter is in the secret word but not in the right position, and gray means the letter is not inside the secret word.


## b. Propose process

## i. What processes will be parallelized using SIMT (GPU/CUDA) or SIMD-based AVX/AVX2/AVX512 assembly project?

- Combinatorial Pattern Evaluation: Every thread evaluates a distinct (guess, secret_word) pair, simulating Wordle's feedback rules via fast bitwise operations.

- Bucket Frequency Distribution: Tallying the frequency of each resulting feedback pattern across the secret word space.

- Shannon Entropy Calculation & Parallel Reduction: Computing across blocks to identify the guess that maximizes information gain.

<img width="216" height="45" alt="image" src="https://github.com/user-attachments/assets/3e409861-d05e-4607-a578-65de3c0839a9" />


## ii. What existing implementations have been done with the proposed process (i.e., related works)? How would it differ from your proposed implementation if it has been parallelized? 

Related Work: Sequential  C++ information-entropy solvers which iterate through loops on the CPU. The information on the theoretical Wordle solver is presented by 3Blue1Brown (2022), which shows the scores of each guess using the Shannon entropy of its feedback distribution. This was implemented using sequential Python code on the CPU. There are other open source solvers with the same approach. The GPU implementation was by mrowan137 and was written in C++ and HIP. This was used with an AMD GPU. Their implementation ranks guesses using the average number of solution words eliminated, evaluated over triplets, so it did not use Shannon entropy. 

Differentiation: The project differs from the ranked guesses using Shannon entropy with the 243 feedback pattern. The target platform will be performed with NVIDIA CUDA on Google Colab. It will also use a parallel design that uses one thread block per guess, a 243-bin shared-memory histogram built with atomic additions, block-level entropy reduction, and CPU fallback when there are a few guesses left. 




## iii. Discuss plans on how to parallelize your proposed process.

We will use a fixed 243-bin (3^5) histogram per guess to count the possible feedback patterns. We will assign one thread block to each guess, with the threads in the block distributing the evaluations across the remaining secret words. Each thread will evaluate a (guess, secret_word) pair and encode the resulting green, yellow, and gray feedback as one of the 243 patterns. The block will accumulate pattern frequencies in a histogram held in shared memory, using atomic operations, and then reduce over the 243 bins to compute the Shannon entropy of the guess. Then, a separate parallel reduction will compare the entropy scores across all guesses to identify the guess with the highest information gain. We will also explore shared memory, atomic operations, and parallel reduction techniques to improve performance compared to the sequential CPU implementation.


## iv. What other processes are in the project but will not be parallelized.

The loading of the secret_word and guess lists, accepting user input for guesses and feedback, and updating the list of possible secret words based on the feedback received will remain on the CPU. The CPU will also handle displaying the recommended guess and its entropy score, memory coordination, and data transfers between it and the GPU.

## c. What are the outputs of your project?

The output of the project will be the ranked list of optimal next guesses calculated by the highest Shannon entropy score. The main comparison benchmark for comparing sequential CPU performance vs parallel CUDA performance in execution time, GPU kernel time, host-device transfer time, single-threaded C++ time, and speedup for CPU over GPU. The verification logs for the GPU entropy compared to the CPU baseline. It will consist of verifications for the feedback patterns, histogram counts, and selected guesses. The floating-point entropy values will also be compared with an absolute tolerance of 1x10^-4 and a relative tolerance of 1x10^-5 will also be shown.

## 2.) Proposed target implementation platform of the proposed project

The target implementation platform for the project consists of using Google Colab’s NVIDIA Tesla T4 cloud GPU with CUDA support. The core scripts will be implemented using C++. This includes the C++ baseline implementation comparison, the C++ implementation will have the same word list and packed word format as the CUDA implementation. GitHub will be used for version control and documentation of the project.


## 3.) Mid-project milestones of the proposed project

The milestone at week 10 for the mid-project demonstration will feature the functional sequential CPU baseline that has the entropy calculation for a single turn and the basic CUDA kernel executing pattern matching and memory transfer for the host and device of the subset of words. The program should have matching histograms from the baseline, and entropies match within the absolute and relative tolerance. The final delivery at week 13 will be the full integrated CUDA entropy solver code. Benchmark reports for CPU vs GPU execution speeds across the 12,932 x 2,315 = 30,030,180  evaluations. There should be zero integer mismatch, and entropy within tolerance. The GitHub will also be provided, containing the project, documentation, and results.

## 4. References

[1] Mrabet, A. (2023, November 4). Solving Wordle with computer science. Ahmed Mrabet — Data Scientist & ML Engineer. https://ahmedmrabet.me/blog/solving-wordle-with-computer-science 

[2] mrowan137. (n.d.). Wordle-GPU [Source code]. GitHub. https://github.com/mrowan137/wordle-gpu

[3] Sanderson, G. (3Blue1Brown). (2022). Solving Wordle using information theory. Video and source code: 
https://github.com/3b1b/videos/tree/master/_2022/wordle 
