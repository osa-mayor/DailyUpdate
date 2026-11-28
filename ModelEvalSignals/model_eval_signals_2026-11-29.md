# Model & Eval Signals (2026-11-29)

## 오늘의 요약
Hugging Face에서는 경량화 및 특정 기능(OCR, Uncensored)에 특화된 모델들이 주목받았으며, LiveCodeBench에서는 Gemini 및 O4-Mini 모델들이 상위권 성적을 기록하며 코딩 성능 경쟁을 보여주었습니다.

### 오늘의 핵심 포인트
- Hugging Face에서 OCR 및 이미지-텍스트 변환 기능을 갖춘 경량 모델(Inkling-2-Mini 등)의 높은 관심도 확인
- LiveCodeBench 벤치마크에서 Gemini 시리즈와 O4-Mini 모델이 상위권 성적 기록
- GGUF 포맷 및 특정 태그(Uncensored, image-to-text)를 활용한 모델 배포 및 다운로드 증가

**오늘의 태그**: HuggingFace, LiveCodeBench, LLM_Trending

## 1. [llamaindex/OCRia-nano-1](https://huggingface.co/llamaindex/OCRia-nano-1)
**Source**: HF Model Trending | **Signal Type**: model_trending | **Category**: Model Trending

### 요약
llamaindex에서 공개한 OCRia-nano-1 모델이 Hugging Face에서 주목받고 있습니다. 이 모델은 image-to-text 파이프라인을 지원하는 경량 모델로 보입니다.

### 핵심 포인트
- llamaindex/OCRia-nano-1 모델의 Hugging Face 트렌딩 기록
- image-to-text 태그를 사용하는 OCR 관련 모델
- 약 9,982회의 다운로드와 402개의 likes를 기록 중

**태그**: llamaindex, OCRia-nano-1, image-to-text

**Metrics**: {"likes": 402, "downloads": 9982, "num_parameters": 0, "pipeline_tag": "image-to-text"}

### 원문 설명
likes=402, downloads=9982, pipeline_tag=image-to-text

---

## 2. [AtomicChat/Inkling-2-Mini-Uncensored-GGUF](https://huggingface.co/AtomicChat/Inkling-2-Mini-Uncensored-GGUF)
**Source**: HF Model Trending | **Signal Type**: model_trending | **Category**: Model Trending

### 요약
AtomicChat에서 공개한 Inkling-2-Mini-Uncensored-GGUF 모델이 높은 다운로드 수를 기록하며 주목받고 있습니다. 이 모델은 image-text-to-text 파이프라인을 지원하는 약 26B 파라미터 규모의 모델입니다.

### 핵심 포인트
- Inkling-2-Mini-Uncensored-GGUF 모델의 높은 사용자 유입(downloads 1,297,386회) 확인
- 약 26B(26,070,385,152) 파라미터 규모의 모델
- image-text-to-text 파이프라인을 지원하는 멀티모달 성격의 모델

**태그**: Inkling-2-Mini-Uncensored-GGUF, image-text-to-text, GGUF

**Metrics**: {"likes": 1091, "downloads": 1297386, "num_parameters": 26070385152, "pipeline_tag": "image-text-to-text"}

### 원문 설명
likes=1091, downloads=1297386, pipeline_tag=image-text-to-text

---

## 3. [ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF)
**Source**: HF Model Trending | **Signal Type**: model_trending | **Category**: Model Trending

### 요약
ISTA-DASLab에서 공개한 Inkling-2-Mini-GSQ-RCO-GGUF 모델이 Hugging Face에서 주목받고 있습니다. 약 26B 파라미터를 가진 이 모델은 text-generation 태그로 분류되어 높은 다운로드 수를 기록 중입니다.

### 핵심 포인트
- ISTA-DASLab에서 배포한 Inkling-2-Mini-GSQ-RCO-GGUF 모델의 트렌딩 현황
- 약 26B(26,070,385,152) 파라미터 규모의 text-generation 모델
- 97,896회의 높은 다운로드 수를 기록하며 사용자 관심을 받고 있음

**태그**: Inkling-2-Mini-GSQ-RCO-GGUF, text-generation, Hugging Face

**Metrics**: {"likes": 354, "downloads": 97896, "num_parameters": 26070385152, "pipeline_tag": "text-generation"}

### 원문 설명
likes=354, downloads=97896, pipeline_tag=text-generation

---

## 4. [LiveCodeBench top model: O4-Mini (High)](https://livecodebench.github.io/leaderboard.html)
**Source**: LiveCodeBench | **Signal Type**: benchmark_snapshot | **Category**: Benchmark Leaderboard

### 요약
LiveCodeBench 벤치마크에서 O4-Mini (High) 모델이 상위 성적을 기록했습니다. 해당 모델은 4개의 문제를 대상으로 테스트를 진행했습니다.

### 핵심 포인트
- LiveCodeBench 벤치마크 결과 O4-Mini (High) 모델이 상위권을 기록함
- 테스트에 사용된 문제 수는 총 4개임
- avg_pass@1 지표는 25.0을 기록함

**태그**: LiveCodeBench, O4-Mini (High), benchmark_snapshot

**Metrics**: {"avg_pass_at_1": 25.0, "problem_count": 4, "model": "O4-Mini (High)"}

### 원문 설명
avg_pass@1=25.0, problems=4

---

## 5. [LiveCodeBench top model: Gemini-2.5-Pro-06-05](https://livecodebench.github.io/leaderboard.html)
**Source**: LiveCodeBench | **Signal Type**: benchmark_snapshot | **Category**: Benchmark Leaderboard

### 요약
LiveCodeBench 벤치마크에서 Gemini-2.5-Pro-06-05 모델이 상위 성적을 기록했습니다. 해당 모델은 4개의 문제를 대상으로 테스트를 진행했습니다.

### 핵심 포인트
- Gemini-2.5-Pro-06-05 모델이 LiveCodeBench에서 top model로 기록됨
- 테스트 결과 avg_pass@1 지표에서 25.0을 달성함
- 총 4개의 문제를 대상으로 벤치마크가 수행됨

**태그**: LiveCodeBench, Gemini-2.5-Pro-06-05, benchmark_snapshot

**Metrics**: {"avg_pass_at_1": 25.0, "problem_count": 4, "model": "Gemini-2.5-Pro-06-05"}

### 원문 설명
avg_pass@1=25.0, problems=4

---

## 6. [LiveCodeBench top model: Gemini-2.5-Flash-04-17](https://livecodebench.github.io/leaderboard.html)
**Source**: LiveCodeBench | **Signal Type**: benchmark_snapshot | **Category**: Benchmark Leaderboard

### 요약
LiveCodeBench 벤치마크에서 Gemini-2.5-Flash-04-17 모델이 상위 성적을 기록했습니다. 해당 모델은 4개의 문제를 대상으로 avg_pass@1 25.0%를 달성했습니다.

### 핵심 포인트
- LiveCodeBench 벤치마크 결과 Gemini-2.5-Flash-04-17 모델이 상위권을 기록함
- 4개의 문제를 대상으로 테스트가 진행됨
- avg_pass@1 지표에서 25.0%의 성능을 보임

**태그**: LiveCodeBench, Gemini-2.5-Flash-04-17, benchmark_snapshot

**Metrics**: {"avg_pass_at_1": 25.0, "problem_count": 4, "model": "Gemini-2.5-Flash-04-17"}

### 원문 설명
avg_pass@1=25.0, problems=4

---

