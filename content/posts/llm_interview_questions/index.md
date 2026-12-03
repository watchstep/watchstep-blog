---
title: "👨‍🎨 LLM Interview Questions (Updating)"
date: 2026-12-03T00:00:00+09:00
draft: false
weight: 50
categories: ["LLM", "Interview"]
tags: ["LLM", "Interview"]
---

- [Top 50 Essential LLM Interview Questions](https://www.linkedin.com/posts/hoang-van-hao_top-50-linkedin-llm-interview-questions-activity-7332959385280778240-lyU0?utm_source=share&utm_medium=member_desktop&rcm=ACoAAD5dx5AB5PI8JKVsR5ySiXAH-a9FV3TNjrw)
- [50 Shades of LLM Questions](https://www.linkedin.com/posts/bhavishya-pandit_50-llm-interview-questions-activity-7268119633180704769-ur2D?utm_source=share&utm_medium=member_desktop&rcm=ACoAAD5dx5AB5PI8JKVsR5ySiXAH-a9FV3TNjrw)

위의 인터뷰 질문들을 활용했습니다.

## 1/ What is tokenization, and why is it important in LLMs?

tokenization(토큰화)는 텍스트를 더 작은 단위인 token으로 쪼개는 것이다. 여기서 token은 word일수도, subword, character일 수 있다.

language model에 있어 tokenization과 embedding은 필수적이다. 모델이 raw data 자체를 바로 입력받을 수 없기 때문에 tokenization한 후, embedding을 통해 수치 표현으로 변환하는 과정이 필요하다.

<img width="400" height="auto" alt="" src="image_1.png" />

[https://platform.openai.com/tokenizer](https://platform.openai.com/tokenizer)

GPT-5 tokenizer 예시를 살펴보면, 입력된 텍스트를 부분 부분 쪼개는 것을 확인할 수 있다. tokenizer에 따라 주어진 텍스트를 토큰화하는 방식이 다르다. 

“word”, “subword”, “character”, ‘byte” 단위로 토큰화하는 방법이 있는데, 보통 subword token으로 토큰화하는 방법이 일반적이다. subword tokenizer로 대표적인 것이 [BPE;Byte Pair Encoding](https://huggingface.co/papers/1508.07909)이다. 자주 등장하는 문자는 하나로 만들고, 드물게 나오는 것은 부분 단어로 쪼개는 방식이다.

tokenizer는 입력 텍스트를 처리하는 encoding과 출력 토큰를 다시 텍스트로 변환하는 decoding도 하기도 한다.

🧐 **토큰 수는 곧 API 비용!**

일반적으로 API 사용량 기준을 사용한 token 수에 따라 책정한다. 즉, API 비용은 입력 및 출력 텍스트의 길이에 따라 다르다. 모델마다 사용하는 tokenizer가 다르므로, 즉 모델별 토큰 계산 수도 다르지만, 일반적으로 한국어가 영어보다 더 많은 토큰 수가 필요하다. (예전에 한국어가 영어보다 평균 2배 더 토큰 수를 사용했지만, GPT-4 부터 byte 기준으로 토큰을 쪼개 약 1.1배로 많이 효율화되었다.)

이때, 왜 입력(prefill) 비용과 출력 (decode) 비용이 다른지도 고민해보자.

🧐 **코드 모델에게 tokenizer가 공백 문자를 어떻게 처리하는 지가 왜 중요할까?**

코드에서는 공백도 의미를 갖는 문자이기에 (e.g. 4개 들여쓰기) 코드 모델에서는 공백은 중요한 정보이다. 이때, tokenizer가 공백 4칸 `“    “`을 별도의 4개 token으로, 혹은 하나의 token으로 표현하는지에 따라 달라질 수 있다. 4칸 들여쓰기를 하나의 token으로 생각하면 들여쓰기 수준을 쉽게 파악할 수 있는 반면, 각각의 token으로 쪼개 생각하면 4칸 들여쓰기인지 판단하기가 어려워진다. 
이처럼 tokenization 방식 차이만으로도 특정 작업에서 성능이 달라질 수 있으므로 적절한 tokenizer를 고려할 필요가 있다.

[Getting the most out of your tokenizer for pre-training and domain adaptation](https://arxiv.org/html/2402.01035v2) (Meta, 2024)에 따르면, tokenizer의 vocabulary size, pre-tokenization 방식, training data가 모델의 생성 속도, 효과적인 context size, 메모리 사용량, *downstream performance에 영향을 준다고 한다. 
여기서 domain과 데이터 분포에 맞게 설계된 tokenizer를 사용하면 compression이 개선된다고 검증했다. 특히나 코드 도메인에서 이러한 현상이 보였다.  

*downstream performance는 pretrained model을 하위 특정 테스크에 적용했을 때의 성능을 의미함.

<img width="400" height="auto" alt="" src="image_2.png" />

## 2/ How do LLMs manage out-of-vocabulary (OOV) words?

tokenizer를 만들 때 중요한 하이퍼파라미터 중 하나가 vocabulary size, 즉 어휘사전의 크기다. 
주로 30K, 50K가 많이 사용되었다가, 최근에는 100K와 같이 더 큰 vocabulary를 사용하는 모델이 늘고 있다.

사전 크기가 너무 작으면, 자주 등장하는 단어도 쪼개져 토큰 수가 늘어나 동일한 context window 안에 들어갈 수 있는 실제 텍스트 양이 줄어들어 비효율적이다. 반대로 너무 크면, 다음 단어를 예측할 때마다 사용하지 않는 모든 단어의 확률을 계산하여 메모리 사용량과 계산 비용이 증가할 수 있다.

그래서 tokenizer는 보통 자주 쓰는 표현은 하나의 토큰으로 하고, 드물게 등장하는 표현은 더 작은 단위로 쪼개는 방식으로 절충하고자 한다.

word 단위의 tokenizer일 때는 사전에 없는 단어 OOV 단어가 나오면 unknown으로 처리되는 경우가 많았다. 
그러나 subword 단위부터는 단어 전체가 사전에 없더라도 쪼개거나 혹은 character, byte 수준까지 더 쪼개진다면 의미가 전부 사라지지 않는다. 

즉, LLMs은 OOV 단어를 통째로 unknown 취급하지 않고, subword, character, byte 단위로 쪼개 처리하여 OOV 문제를 완화한다.

## 3/ What are embeddings, and how are they initialized in LLMs?

embedding은 모델이 token을 처리할 수 있도록, 즉 텍스트 (이미지 등)를 이해하고 처리하기 위해 숫자 형태로 변환한 dense, continuous vector representations이다. 

LLM에서 embedding은 보통 학습 사전에 random initialization된다. 이전에는 word2vec이나 GloVe 같은 사전학습된 *정적 단어 임베딩을 사용했지만, 최근에는 token 혹은 word embedding을 랜덤 초기화한 후 처음부터 학습하는 경우가 일반적이다.

*정적 임베딩: “배”가 먹는 배, 타는 배, 신체 배와 같이 의미가 달라도 정적 임베딩은 같은 벡터 표현을 사용함.

👀 [허깅페이스에서 다양한 오픈소스 임베딩 모델을 확인할 수 있다.](https://huggingface.co/models?other=embeddings)

## 4/ What is n-gram?

n-gram은 '연속된 n개의 토큰 묶음'이다. 두 개의 토큰을 묶으면 bigram, 세 개의 토큰을 묶음녀 trigram이라 부른다.

n-gram language model은 바로 직전의 n-1개의 토큰을 기반으로, 다음 토큰을 예측하는 언어 모델이다. (bigram 모델이면, 바로 앞의 토큰 하나를 보고, 다음 토큰을 예측.)
n-gram language model은 Statistical Language Model로, 단어 등장 빈도를 바탕으로, 그 다음으로 가장 빈번하게 사용되는 단어를 찾아 출력한다. 
그러다보니, 문맥과 문법을 이해하기가 어렵다. (단순히 단어가 얼마나 등장했는지를 고려하기 때문.)

n-gram 모델 이후로, RNN, LSTM 을 거쳐 Transformer 기반 모델로 발전하면서, 문장의 의미나 관계를 반영해 다음 단어를 예측할 수 있게 되었다.

## 5/ How does the attention mechanism function in transformer models?

🧐 **Transformer에 관하여 [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/)에서 자세히 다루고 있으므로 참고하길 바란다.**

<img width="450" height="auto" alt="" src="image_3.png" />

---

Transformer 논문 제목이 [“Attention Is All You Need”](https://arxiv.org/abs/1706.03762)인 것과 같이 attention은 transformer에 있어 매우 중요한 매커니즘이다. (*비틀즈의 ‘All You Need Is Love’ 노래에서 논문 제목을 참고했다고 한다.)

<img width="450" height="auto" alt="" src="image_4.png" />

오른쪽 transformer 블록을 보면, 보통 attention layer와 feedforward layer로 구성되어 있다.

먼저, attention layer를 살펴보자. 
language model에게 context는 무척 중요하다.
예를 들어, “배”라고 하면 과일인지, 신체 부위인지, 선박인지 알기 어렵다. 그러나 주변 문맥을 통해 먹는 배인지, 타는 배인지 구분할 수 있다. “나는 배를 먹었다.”에서 “먹었다”를 참고해 여기에서의 “배”가 먹는 배라는 것을 알 수 있는 것처럼 말이다.
이때, attention은 현재 token이 문맥 안의 어떤 token들을 얼마나 참고해야 하는지 계산하는 매커니즘이다. (self인 경우, 각 token이 자기 자신을 포함한 동일한 sequence 내 token들을 참고하기 때문.)
즉, 하나의 sequence에서 모든 token을 똑같이 중요하게 다루는 게 아니라, 각 단계마다 가장 관련성이 높은 token에 더 “attention”한다.

*또한 생성형 모델은 보통 한 번에 하나의 토큰을 생성하는데, attention을 통해 하나의 특정 토큰을 처리할 때 문맥을 통합하도록 도와준다.*

<img width="450" height="auto" alt="" src="image_5.png" />

1. **관련성 점수 계산:** 현재 토큰이 참고할 수 있는 다른 토큰들과의 관련성 점수 계산.
2. **정보 통합:** 계산된 관련성 점수를 가중치로 사용해 다른 토큰들에서 얻은 정보를 가중합하고, 현재 토큰의 새로운 출력 벡터 계산.

## 6–8/ Scaled dot-product attention {#6-how-does-the-dot-product-contribute-to-self-attention}

- 6/ How does the dot product contribute to self-attention?
- 7/ How is the softmax function applied in attention mechanisms?
- 8/ How are attention scores calculated in transformers?

$$
Attention(Q,K,V)=softmax(\frac{QK^T}{\sqrt{d}})V
$$

- Query; Q $X W_q$
e.g. 검색어
- Key; K $X W_K$
e.g. 참고할 수 있는 태그
- Value: V $X W_v$
e.g. 실제 내용
- $d$ : Key 벡터 차원

$Q \centerdot K^T$ : 현재 위치의 Query 벡터와 Key 행렬을 곰하여 현재 위치의 토큰이 다른 토큰과 얼마나 관련 있는지 (token relevance) 내적(dot product) 계산. ➡️ 높은 점수는 해당 토큰들이 서로 관련성이 높다는 의미. 
연산 복잡도가 $O(N^2)$로  sequence 길이가 길어질수록 계산량이 기하급수적으로 증가하는 문제가 있음.

$\frac{{QK^T}}{\sqrt{d}}$ : 차원이 너무 커지면 값이 너무 커지므로 $\sqrt{d}$로 스케일링.

$softmax( \centerdot )$: $softmax$를 적용해 점수의 합이 1이 되도록 확률처럼 변환. (normalization)

이와 같이 계산된 attention weight를 사용해 각 토큰의 value $V$에 가중합하여 관련성이 더 높은, 즉 문맥적으로 더 중요한 토큰 정보를 더 많이 반영한 출력 벡터 계산. 

<img width="400" height="auto" alt="" src="image_6.png" />

[https://flow.byhand.ai/self-attention?utm_source=substack&utm_medium=email](https://flow.byhand.ai/self-attention?utm_source=substack&utm_medium=email)

- **model size ($X$’s height) ⬆️ 하면 score matrix $S$의 크기가 달라질까?**
No, score matrix $S$는 그대로 같다. score matrix $S$는 모델의 크기와 상관없이 항상 sequence length x sequence length 크기이기 때문이다. 모델 사이즈와 상관없이 attention은 순전히 sequence length와 key dimension에 의해 영향을 받는다. 
모델 크기가 증가하면, input인 $X$의 feature 차원이 커지면서 $W_q, W_k, W_v$의  크기가 커진다.
- **sequence length ( $X$’s width) ⬆️ 하면 $W_q, W_k, W_v$의 크기가 달라질까?**
No, sequence length가 증가해도 어떠한 가중치 행렬(weight matrix)도 달라지지 않는다. $W_q, W_k, W_v$는 **** 모델의 학습 파라미터로, sequence length 즉 토큰 개수와는 무관하다.  context window가 5K에서 5M로 증가하더라도, 모델의 크기는 변하지 않았던 것처럼 말이다.
    
    가중치 행렬은 변하지 않더라도, attention score를 계산하기 위해 사용되는 $S, A$ 는 sequence length에 따라 커진다.
    
- **key dimension ( $K$’s height)가 ⬆️ 하면 attention matrix $S = QK^T$ 의 크기는 달라질까?**
No, key dimension은 각 토큰이 가진 query, key 벡터의 길이다. 따라서 key dim이 증가하면, query와 key 벡터의 길이는 커질 것이다. 그러면 점점 dot product 계산량이 많아진다.
    
    $Q$ : $(n, d_k)$, $K$: $(d_k, n)$  $S = QK^T$ $(n,d_k) \times (d_k,n) = (n, n)$ $A = softmax(S)$
    다만 attention score matrix $S$ 와 attention weight matrix $A$는 변하지 않는다. key dim과 상관없이 항상 sequence length x sequence length 때문이다. 
    

**👀 [AI by Hand | Self Attention Flow ~ New Release!](https://open.substack.com/pub/aibyhand/p/self-attention-flow-new-release?utm_campaign=post-expanded-share&utm_medium=web)**

## 9/ What is multi-head attention, and how does it enhance LLMs?

<img width="450" height="auto" alt="" src="image_7.png" />

$$
MultiHead(Q, K, V) = Concat(Attention(Q_1, K_1, V_1), ..., Attention(Q_h, K_h, V_h))W^O
$$

Scaled Dot-Product Attention은 하나의 attention 계산 과정으로, 여기서 Mask (opt.)는 다음 토큰을 예측하는 decoder 같은 경우 causual mask를 사용해 현재 토큰 이후의 토큰을 참고하지 못하도록, 오직 이전 토큰들만 참고하도록 가리는 역할을 한다. 

Multi-Head Attention은 서로 다른 projection을 사용한 ( 즉, 서로 다른 $Q, K, V$ projection matrix) 여러  개의 attention head를 병렬로 수행하는 방식이다. 이를 통해 문장 내 다양한 패턴 패턴을 여러 관점에서 동시에 파악할 수 있다.

## 10/ What are positional encodings, and why are they used?

## 11/ How do transformers address the vanishing gradient problem?

## 12/ What are Seq2Seq models?

<img width="450" height="auto" alt="" src="image_8.png" />

[https://medium.com/@fraidoonomarzai99/seq2seq-encoder-decoder-and-attention-mechanism-in-depth-417ef88037f1](https://medium.com/@fraidoonomarzai99/seq2seq-encoder-decoder-and-attention-mechanism-in-depth-417ef88037f1)

Seqeunce-to-Sequence; Seq2Seq 모델은 말그대로 하나의 sequence를 입력받아 다른 sequence로 출력하는 모델이다. 예를 들어 기계 번역과 같이 한국어 문장을 영어 문장으로 번역하는 데 사용된다.

전통적인 Seq2Seq 모델은 RNN 기반의 enoder-decoder 아키텍처로 되어 있다.

- **Encoder**: input sequence의 토큰을 순차적으로 입력받아 hidden state를 업데이트한다. 마지막 hidden state를 context vector로 사용해, input sequence 정보를 하나의 벡터로 압축한다. 
- **Decoder**: encoder로부터 context vector를 전달받아 output sequence를 생성한다. 이전에 생성한 토큰을 다시 입력받아 다음 토큰을 예측한다. 위 그림을 기준으로 설명하자면, W를 입력받아 X를 생성하고, 생성한 X를 다시 입력하여 Y를 생성한다. 문장의 끝을 나타내는 <EOS> 토큰이 생성될 때까지 이 과정을 반복한다.

그러나 전통 Seq2Seq은 다음과 같은 한계가 있다.
- **Infromation Bottleneck**: input sequence의 길이와 상관없이 입력 정보를 고정된 크기의 context vector에 압축해야 한다. 그래서 입력 길이가 길어질수록 필요한 정보를 보존하기 어렵다.
- **Long-term Dependecy**: vanishing gradient(backpropagation 중 gradient가 점점 작아져 학습 신호가 약해지는 문제)로 인해 긴 입력이 들어오면 앞부분의 정보가 뒤의 정보까지 제대로 전달되지 않아 학습이 안 되는 문제가 있다. 그래서 멀리 떨어진 토큰 간의 관계를 학습하기 어려워진다.

<img width="450" height="auto" alt="기본 Seq2Seq와 Attention 기반 Seq2Seq 비교" src="image_9.png" />

이러한 문제를 완화하기 위해 LSTM, GRU과 같은 모델이 나왔었다.
이후 Attention 기반 Seq2Seq 모델은 decoder가 encoder의 모든 hidden state를 사용하여 decoder의 각 토큰 생성 시점마다 새로운 context vector를 계산한다. (하나의 고정된 context vector에 의존하지 않음)

- 위 그림에서 $h_1, \dots, h_T$는 encoder가 각 입력 토큰을 처리한 후 얻은 hidden state이며, $s_t$는 decoder의 t번째 hidden state이다.
- decoder의 이전 hidden state($s_{t-1}$)와 encoder의 각 hidden state 간의 relevance(attention score)을 계산한다.
- attention score에 softmax 함수를 적용해, 합이 1이 되는 attention weight($\alpha_{t,i}$)를 계산한다.
- 각 encoder hidden state에 attention weight를 곱한 후 합산해 context vector를 생성한다.
- decoder는 계산된 context vector를 활용하여 다음 토큰($y_t$)을 예측한다.

## 13/ How do transformers improve on traditional Seq2Seq models?

## 14/ How do encoders and decoders differ in transformers?

## 15/ What is masked language modeling, and how does it aid pretraining?

## 16/ What defines a Large Language Model (LLM)?

## 17/ What challenges do LLMs face in deployment?

## 18/ How do autoregressive and masked models differ in LLM training?

## 19/ What is next sentence prediction, and how does it enhance LLMs?

## 20/ What is the context window in LLMs, and why does it matter?

context window 혹은 context length는 LLM이 한 번에 처리할 수 있는 최대 토큰 수로, 쉽게 말해 입력 텍스트를 이해할 수 있는 모델의 “메모리”이다. 
context window가 중요한 이유는, context window가 크면 더 긴 텍스트를 한 번에 입력할 수 있어, 앞의 내용을 까먹지 않고 더 일관되게 답할 수 있기 때문이다. 다만, context window가 커질수록 계산 비용도 함께 증가한다.

현재, 2026년 기준 최신 모델은 1M tokens 수준의 방대한 context window를 지원하고 있다.
(1M tokens이면 약 1,500 페이지의 문서를 처리할 수 있는 것이다.)

## 21/ How can LLMs avoid catastrophic forgetting during fine-tunning?

## 22/ How does PEFT mitigate catastrophic forgetting?

## 23/ What is LoRA and QLoRA?

## 24/ What is model distillation, and how does it benefit LLMs?

## 25/ What is overfitting, and how can it be mitigated in LLMs?

## 26/ What are generative vs. discriminative models in NLP?

## 27/ Why is cross-entropy loss used in language modeling?

## 28/ How are gradients computed for embeddings in LLMs?

## 29/ How does the chain rule apply to gradient descent in LLMs?

## 30/ What is the Jacobian matrixs role in transformer backpropagation?

## 31/ How do eigenvalues and eigenvectors relate to dimensionality reduction?

## 32/ What is KL divergence, and how is it used in LLMs?

## 33/ What are the steps in Retrieval-Augmented Generation (RAG)?
