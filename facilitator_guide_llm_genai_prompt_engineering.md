# Facilitator Guide: Introduction to LLM, GenAI & Prompt Engineering
**Session Duration:** 60 minutes | **Audience:** Mixed — non-tech and tech bachelor students | **Format:** Theory only, slides-based

---

## Before You Walk In

- [ ] Open the PPTX on your laptop and test the projector connection
- [ ] Have ChatGPT or Gemini open in a browser tab — you will use it live for demonstrations
- [ ] Know these three numbers by heart: **GPT-4 has ~1.8 trillion parameters**, **GPT-4's context window is 128,000 tokens**, **GPT-4 training cost ~$100M**
- [ ] Write this on the board before students arrive: `"The student opened their ___"` — your opening hook
- [ ] Silence your phone — you will be live-demoing on screen

---

## Room & Energy Check (Before Slide 1)

- Greet students as they come in
- Point to the board and say nothing — let them wonder what the sentence means
- Once settled, ask: **"What word comes next?"** — almost everyone will say "laptop" or "book"
- Use this to launch straight into Slide 1 without introduction

---

## Slide-by-Slide Facilitation Notes

---

### Slide 1 — Title Slide
**Time: 0:00–1:00**

- Do not read the title out loud — students can read
- Say: *"Today we step away from code completely. No notebooks, no Keras, no NumPy. Just ideas. By the end of this session you will understand the technology behind ChatGPT, Gemini, and every AI tool you have used — and you will know how to use them better."*
- Pause 3 seconds, then move on

---

### Slide 2 — Agenda
**Time: 1:00–3:00**

- Walk through the three sections briefly
- Say: *"Each section is 20 minutes. We go from the big picture — what GenAI is — to how LLMs work under the hood — to something immediately practical: how to write better prompts."*
- Tell students: *"There is no code today. But this is not a light session. Pay attention — what we cover here is what most people in the industry are still learning."*
- Key message to set: **this session has real career value even for non-tech students**

---

### Slide 3 — What is Generative AI?
**Time: 3:00–8:00**

- Read the definition line once, then close the laptop and rephrase it in plain words:
  - *"Old AI: you show it 1000 photos of cats and dogs, it learns to say which is which. GenAI: you describe a cat in words and it draws one for you. It creates, not just classifies."*
- Walk through each of the 6 cards — ask students to raise hands if they have used it:
  - **Text** → ChatGPT, Gemini
  - **Images** → Midjourney, DALL·E
  - **Audio** → Suno (play a 5-second clip if you have one downloaded)
  - **Video** → Sora (most students have seen viral clips)
  - **Code** → GitHub Copilot, ChatGPT
  - **3D/Data** → most students will not know this one — that is fine
- **Class question:** *"Has anyone used any of these for their studies or assignments in the last month?"*
  - Expected: most raise hands for ChatGPT
  - Follow up: *"And how many of you knew exactly what was happening inside when you typed your prompt?"*
  - Expected: very few — use this to motivate the next section

---

### Slide 4 — Where GenAI Fits in the AI Family
**Time: 8:00–12:00**

- This slide is about **positioning**, not new content
- Point to the outermost box: *"AI is anything a machine does that used to require human intelligence — playing chess, recognising faces, recommending a Netflix show."*
- Point to ML box: *"Machine Learning is the subset where the machine learns from data. Everything we did in Weeks 8 and 9 — Logistic Regression, Random Forest, K-Means — that is all here."*
- Point to Deep Learning: *"Neural networks with many layers. Sessions 57 to 61 — everything with Keras, RNN, LSTM — lives here."*
- Point to GenAI box (blue, innermost): *"GenAI is the newest layer inside Deep Learning. You have already learned all the outer rings. Today we look at the innermost one."*
- **Key message:** *"You are not starting from scratch. You already understand the foundation. GenAI is built on the same neural network principles you have already studied."*
- Do not spend more than 4 minutes here — it is context-setting, not content

---

### Slide 5 — The GenAI Landscape
**Time: 12:00–17:00**

- Do not try to cover every tool — pick 2–3 the students know
- **Text/LLMs column:**
  - ChatGPT and Gemini — every student knows these
  - Claude — mention briefly
  - **Llama** — *"This one is important: Meta released Llama as open source. Anyone can download it and run it on their own computer. Not everything requires a paid subscription."*
- **Images column:**
  - Midjourney — most students have seen AI art
  - Adobe Firefly — relevant because it is built into Photoshop
- **Audio/Video column:**
  - Suno — if you have internet, play 10 seconds of an AI-generated song live
  - Sora — mention the viral videos
- **Class question:** *"Which of these do you think will most impact jobs in Nepal in the next 5 years?"*
  - Accept all answers — good for discussion, no wrong answer
  - Common answer: ChatGPT for writing → affirm, then add customer support bots and code generation
- **Important to mention:** *"The pace of change here is unlike anything in software history. Tools that did not exist 2 years ago are now used by millions every day. This landscape will look completely different in another 2 years."*

---

### Slide 6 — What is an LLM?
**Time: 17:00–22:00**

- **This is the most important conceptual slide in Section 1**
- Return to the board: *"Remember the sentence — 'The student opened their ___'. The model has seen billions of sentences. It has learned that in modern writing, 'laptop' comes after this more often than 'scroll' or 'umbrella'. That is it. That is the core of GPT-4."*
- Point to the example box on the slide — read the probabilities:
  - *"laptop 42%, book 31%, bag 18%. The model picks the most likely next token. Then it does it again. And again. 500 times to write one paragraph."*
- Walk through the three cards:
  - **Large:** *"Trained on hundreds of billions of words. If you printed the training data, the stack of paper would be taller than Everest."*
  - **Language:** *"Text in, text out. It does not see images natively, it does not browse the internet in real time — unless you give it a tool to do so."*
  - **Model:** *"A neural network. The same kind of thing you built in Sessions 57–59, just with billions of parameters instead of 4,000."*
- **Common misconception to address now:** *"ChatGPT does not think. It does not reason. It predicts. Everything you experience as intelligence is the result of extremely sophisticated pattern matching on enormous data."*
- Allow 1 minute for questions before moving to Slide 7

---

### Slide 7 — Real-World Impact / Nepal
**Time: 22:00–27:00**

- This slide grounds everything in local relevance — **read each card slowly and add context**
- **Customer Support Bots:**
  - *"Next time you chat with a bank or telecom company online at 2am and get an instant response — that is likely an LLM. No human. No waiting."*
- **Candidate Screening:**
  - *"merojob has thousands of CVs. Manually reading each one is impossible. LLMs scan, score, and rank candidates in seconds. This is already happening."*
- **Devanagari OCR:**
  - *"Nepal has decades of knowledge trapped in physical documents — land records, court judgments, medical records — in Devanagari script. LLMs are unlocking that knowledge. This is genuinely nation-building work."*
- **Code Generation:**
  - *"Developers at Fusemachines, Leapfrog, and Cotiviti Nepal use Copilot daily. It is not replacing them — it is making them 2-3x faster."*
- **Education (last card):**
  - Pause here
  - *"This one is about you. You have used ChatGPT for studying. That is fine. But knowing how it works — and what it cannot do — makes you a better user of the tool."*
- **Transition to Section 2:** *"We have covered what GenAI is and where it is used. Now let us open the hood and understand how it actually works."*

---

### Slide 8 — Tokenisation
**Time: 27:00–33:00**

- This is the first technical slide — slow down
- **Live demonstration (highly recommended):**
  - Go to **platform.openai.com/tokenizer** in your browser
  - Type: `Data Science with Python is fun`
  - Show students the coloured token breakdown live
  - It will show 7 tokens — matches the slide exactly
- **Narrate the coloured boxes on the slide:**
  - *"See how 'Science' splits into 'Sci' and 'ence'? That is because the tokeniser learned common subword patterns from training data. 'Sci' appears in many words — 'scientific', 'scientist'. Splitting makes the vocabulary more efficient."*
- **The three fact cards:**
  - **~100,000 tokens:** *"This is the vocabulary. Not words — tokens. Some tokens are full words, some are word fragments, some are punctuation."*
  - **1 token ≈ ¾ of a word:** *"So 1000 words ≈ 1333 tokens. This matters for pricing — most LLM APIs charge per token."*
  - **Context window:** *"128,000 tokens for GPT-4. That is about 90,000 words — roughly a full novel. Older models had 4,000 tokens. This is why early ChatGPT 'forgot' your conversation after a few exchanges."*
- **Class question:** *"If Nepali text uses more tokens per word than English, what does that mean for cost and context?"*
  - Expected: more expensive, less text fits in the context window
  - Affirm: *"Exactly — languages not well represented in training data are at a disadvantage. This is an active area of research."*

---

### Slide 9 — Attention
**Time: 33:00–38:00**

- **Start with the problem, not the solution:**
  - *"Before 2017, sequence models like RNNs — which you just learned — had to compress all context into a single hidden state. Like whispering a message down a line of 100 people. By the end, the message is garbled."*
- **Introduce the two example boxes together:**
  - *"The word 'bank' appears in both sentences. But it means completely different things. How does the model know which meaning to use?"*
  - *"In the first sentence, 'bank' is close to 'river'. Attention gives 'river' high weight when computing the meaning of 'bank'. Result: riverbank."*
  - *"In the second sentence, 'bank' is close to 'money' and 'deposited'. High attention on those. Result: financial institution."*
- **The key insight:**
  - *"Attention lets every word look directly at every other word in the sequence — regardless of distance. No relay race. Direct connection. This is why Transformers replaced RNNs for most language tasks."*
- **Bridge to Section 3:**
  - *"Here is why this matters for you as a prompt engineer: the model is paying attention to everything you write. If your prompt is vague or missing context, the model has nothing useful to attend to. More context in your prompt = better attention = better answer."*
- Keep this slide to 5 minutes — students will not remember the technical details, but the bank analogy will stick

---

### Slide 10 — Training vs Inference
**Time: 38:00–43:00**

- **Address the biggest misconception immediately:**
  - *"How many of you think ChatGPT learns from your conversation and gets smarter every time you chat?"*
  - Most will raise hands or nod
  - *"It does not. Training is done once by OpenAI, on thousands of GPUs, over months. When you chat, you are running inference — read-only. The model's weights do not change. You are not teaching it anything."*
- **Walk through the Training column:**
  - *"Trillions of tokens. Billions of weight updates. The same four-step loop we traced manually in Session 59 — forward pass, loss, backward pass, weight update — repeated billions of times."*
  - *"The result is a model file — essentially a very large binary file containing all the learned weights. GPT-4's weights are hundreds of gigabytes."*
  - *"Cost: estimated $100 million or more to train GPT-4 once. This is why only a few organisations in the world can train frontier models."*
- **Walk through the Inference column:**
  - *"You type a prompt. It becomes tokens. Tokens go through the frozen network — forward pass only, no backpropagation. The model outputs the most likely next token. Repeat until done."*
  - *"The streaming effect — letters appearing one by one — is literally because the model generates one token at a time. It is not showing you a pre-written answer."*
- **Class question:** *"If training costs $100 million and inference is cheap — what does the business model look like?"*
  - Expected: subscription fees, API pricing
  - Affirm and add: *"This is why OpenAI charges monthly. They need to recoup the training cost and fund the next training run."*

---

### Slide 11 — Limitations
**Time: 43:00–48:00**

- **Do not rush this slide — it is the most important for responsible use**
- **Hallucination (top left):**
  - Live demo if possible: ask ChatGPT or Gemini a very specific factual question — *"What was the NEPSE index on 15 January 2024?"*
  - Watch it give a confident but potentially fabricated answer
  - *"The model generated the most statistically likely response. It was not lying — it has no concept of truth. It just predicted what an answer to that question would look like."*
  - **Rule to give students:** *"Treat every factual claim from an LLM as a starting point, not a final answer. Always verify."*
- **Knowledge Cutoff (top right):**
  - *"The model knows nothing after its training cutoff. Ask it about something that happened last month — it will either say it does not know, or worse, hallucinate an answer."*
  - *"This is why tools like Perplexity AI, ChatGPT with web browsing, and Gemini with Google Search exist — they add real-time retrieval on top of the base model."*
- **No Real Understanding (bottom left):**
  - *"LLMs fail on simple logic that a child handles easily: if Ram is taller than Sita, and Sita is taller than Hari, who is shortest? Models often get this wrong. They pattern-match an answer shape, not reason through it."*
  - *"This is where chain-of-thought prompting helps — we will see that in Section 3."*
- **Bias (bottom right):**
  - *"The internet over-represents English, Western, male perspectives. Nepali context, South Asian culture, and non-English languages are underrepresented. If you ask about Nepal-specific topics, treat the answers with extra skepticism."*
- **Transition:** *"Now that we understand what LLMs are, how they work, and where they fail — let us talk about the one skill that lets you work with them effectively: prompt engineering."*

---

### Slide 12 — What is a Prompt?
**Time: 48:00–52:00**

- **Open with a strong framing:**
  - *"The prompt is your only lever. The model cannot see your screen. It cannot read your mind. It cannot look at your previous messages from a different session. It only knows what you type right now. Everything in your prompt is everything it has to work with."*
- **Walk through the dark code box:**
  - *"This is an example of a prompt that uses context — it specifies the topic (NEPSE), the audience (first-time investor), and what kind of answer is expected (risks). We will see why this matters in the next slide."*
- **The five components — give one sentence each:**
  - **Role/Persona:** *"Who should the model pretend to be? A tax advisor? A 5-year-old? The role changes the vocabulary, depth, and tone completely."*
  - **Context:** *"What background does the model need? The more relevant context you give, the more relevant the answer."*
  - **Task:** *"What specifically do you want done? Summarise, translate, compare, write, debug — be explicit."*
  - **Format:** *"How should the output look? Bullet points? A table? 3 sentences? JSON? If you do not specify, the model guesses."*
  - **Constraints:** *"What to avoid? No jargon, under 200 words, in Nepali, no code."*
- **Key message:** *"Not every prompt needs all five. But knowing the five helps you identify what is missing when a response disappoints you."*

---

### Slide 13 — Three Core Techniques
**Time: 52:00–56:00**

- Walk through each column left to right
- **Zero-Shot:**
  - *"This is what everyone does by default — you just ask. No examples, no explanation of format. Works for simple tasks."*
  - *"Ask ChatGPT: 'Classify this as positive or negative: The food was cold and the service was slow.' It knows what you want."*
- **Few-Shot:**
  - *"This is the most underused technique. You show the model 2–3 examples of what you want before asking your real question."*
  - *"Why? Because examples are more specific than descriptions. 'Write formally' is vague. Showing a formal example is precise."*
  - *"This is especially powerful when you have a specific output format that the model keeps getting wrong."*
- **Chain-of-Thought:**
  - *"The surprising one. Adding the phrase 'think step by step' or 'show your reasoning' to a prompt reduces errors on complex questions."*
  - *"Why? Because it forces the model to not jump to a conclusion. It has to generate intermediate steps, and those steps constrain the final answer."*
  - *"Research result: CoT prompting improved GPT-4 performance on a math benchmark from 43% to 78% accuracy. Just by adding a few words."*
- **Quick memory hook:** *"Zero-shot: just ask. Few-shot: show examples. Chain-of-thought: make it think out loud."*

---

### Slide 14 — Bad Prompt vs Good Prompt
**Time: 56:00–61:00**

- **This is the most practical slide — give it full attention**
- For each pair, **cover the good prompt** and ask students to identify what is wrong with the bad one before revealing the issue label
- **Pair 1 — Machine Learning:**
  - Bad: *"Tell me about machine learning"*
  - Ask: *"What is wrong with this prompt?"*
  - Expected: too vague, no format, no audience
  - Reveal good version — point out: role (teacher), audience (1st-year IT student), format (3 bullet points), constraint (no jargon)
- **Pair 2 — Write a CV:**
  - Bad: *"Write a CV"*
  - Ask: *"What does the model not know here?"*
  - Expected: who, what job, what format, what to include
  - Reveal good version — every gap filled
- **Pair 3 — Summarise:**
  - Bad: *"Summarise this document"*
  - This is the trickiest — the model does not know how long, what to focus on, or what format to use
  - Reveal good version — length (5 bullets), format (one sentence each), focus (findings and recommendations), exclusion (ignore background)
- **Close with the rule:**
  - *"A bad prompt makes the model guess. A good prompt makes guessing unnecessary."*
  - Write on board: **Role + Context + Task + Format + Constraints = Good Prompt**

---

### Slide 15 — Prompt Patterns
**Time: 61:00–65:00**

*(Allow slight overrun here — this is practical content)*

- Walk through the 6 cards quickly — 30 seconds each
- **Role Prompting:** *"'You are a senior data scientist with 10 years Nepal fintech experience.' Three things change: vocabulary, depth, and assumed reader. Try it — same question with and without the role prefix gives dramatically different answers."*
- **Output Format:** *"'Respond only in a markdown table.' The model will follow this. You can specify JSON, bullet list, numbered steps, plain paragraph — whatever fits your workflow."*
- **Step-by-Step:** *"'First identify. Then list. Finally conclude.' You are scripting the model's thinking sequence. Very effective for structured analysis."*
- **Constraint Setting:** *"'Exactly 2 sentences. Simple language. No jargon.' Constraints are guardrails. Non-tech audiences need this."*
- **Persona + Audience:** *"'Explain to a 60-year-old farmer in rural Nepal who has never used a smartphone.' The model calibrates its analogies to the reader. This is powerful for communication and education work."*
- **Negative Constraints:** *"'Do NOT include code. Do NOT use bullet points.' Telling the model what not to do is often more effective than telling it what to do. Try it."*
- **Tip to give:** *"Combine patterns. Role + format + constraint together gives you very precise control. That is professional-level prompt engineering."*

---

### Slide 16 — Nepal Use Cases
**Time: 65:00–68:00**

- Read each prompt out loud, slowly
- After each one, ask: *"Can you spot the five components — role, context, task, format, constraint?"*
- **Daraz prompt:**
  - Role: Nepali e-commerce copywriter
  - Context: budget-conscious Kathmandu shoppers
  - Task: write product description
  - Format: 3 sentences + call to action
  - Constraint: highlight value for money
- **merojob prompt:**
  - Role: HR specialist at Kathmandu IT company
  - Context: CV provided, junior Python developer role
  - Task: rate and review
  - Format: table with score, strengths, gaps
  - Constraint: implied — structured and professional
- **Bank/Finance prompt:**
  - Role: implied expert
  - Context: loan agreement document + customer with no banking background
  - Task: summarise
  - Format: bullet points
  - Constraint: plain Nepali, specific sections to highlight
- **Close:** *"These are not hypothetical. These are the kinds of prompts being used in Nepal right now by companies that have figured out prompt engineering. The skill is immediately applicable."*

---

### Slide 17 — Key Takeaways
**Time: 68:00–73:00**

- Do not read the slide — students can read
- Instead, ask: *"Which of these six points surprised you most?"*
- Common answers and how to respond:
  - **"The model doesn't learn from my chat"** → *"Most people assume the opposite. This is why your conversation history disappears and why a new chat starts fresh."*
  - **"Hallucination"** → *"This is the most dangerous misconception in practice. People copy LLM output into reports and presentations without checking. Always verify facts."*
  - **"Training cost $100M"** → *"This is why open source matters. Llama being free to download changes who can access this technology."*
  - **"Bias against Nepali context"** → *"This is worth remembering every time you ask about Nepal-specific topics."*
- Summarise in one sentence: *"LLMs are incredibly powerful pattern-matching systems with real limitations — and your ability to use them well comes down to how you write your prompts."*

---

### Slide 18 — Questions
**Time: 73:00–75:00**

- Open floor
- **Common questions and model answers:**

| Question | Answer |
|----------|--------|
| *"Can I use ChatGPT for exams?"* | *"Check your institution's policy. The skill is learning to use tools well — not hiding that you used them."* |
| *"Will AI replace programmers?"* | *"Augmentation, not replacement. Programmers who use AI tools are faster. Those who do not will be slower. The job changes, it does not disappear — yet."* |
| *"How do I get better at prompt engineering?"* | *"Practice. Rewrite one bad prompt every day. Compare the outputs. That is the fastest way to learn."* |
| *"What is RAG?"* | *"Retrieval Augmented Generation — connecting an LLM to a knowledge base so it can answer questions about your own documents. Common in enterprise applications."* |
| *"Is Nepali language support getting better?"* | *"Yes — rapidly. Models like Gemini have stronger multilingual training. Llama 3 has improved Indic language support. But English still dominates."* |

---

## Timing Summary

| Section | Slides | Target Time |
|---------|--------|-------------|
| Opening + Agenda | 1–2 | 0:00–3:00 |
| Section 01: GenAI & LLMs | 3–7 | 3:00–27:00 |
| Section 02: How LLMs Work | 8–11 | 27:00–48:00 |
| Section 03: Prompt Engineering | 12–16 | 48:00–68:00 |
| Takeaways + Q&A | 17–18 | 68:00–75:00 |

---

## If You Are Running Behind

- **Cut Slide 5** (GenAI landscape) — cover only ChatGPT and Gemini verbally, skip the rest
- **Combine Slides 8 + 9** (Tokenisation + Attention) — spend 4 minutes total instead of 10
- **Skip Slide 15** (Prompt patterns) — go straight from bad/good prompts to Nepal use cases
- **Never cut Slide 14** (bad vs good prompts) — it is the most practical slide in the deck
- **Never cut Slide 11** (limitations) — hallucination is too important to skip

---

## If You Have Extra Time

- **Live demo between Slides 13 and 14:** Open ChatGPT and show zero-shot vs few-shot live
  - Zero-shot: *"Classify this review: 'Delivery was fast and the product worked perfectly.'"*
  - Few-shot: Add 2 examples first — show how the output format changes
- **Live demo on Slide 14:** Ask students to submit a bad prompt, improve it live together as a class
- **Live demo on Slide 11:** Show hallucination by asking about a very specific recent Nepal event

---

## Nepal Examples Quick Reference

| Context | Example to use |
|---------|---------------|
| Recommendation | Daraz product suggestions |
| Job screening | merojob candidate ranking |
| Document digitisation | Devanagari government records |
| Code productivity | Fusemachines, Leapfrog developers |
| Finance | NEPSE prediction, loan document summarisation |
| Education | Students using ChatGPT for exam prep |

---

## Common Student Misconceptions — Handle These Proactively

- **"ChatGPT is always connected to the internet"** → No — base model has a knowledge cutoff. Web browsing is a plugin/tool added on top
- **"The model learns from my conversation"** → No — inference is read-only, weights are frozen
- **"More parameters = always better"** → Not always — smaller, well-trained models can outperform large ones on specific tasks
- **"Prompt engineering is just for tech people"** → No — it is a communication skill, like writing a good email or briefing a colleague
- **"If it sounds confident, it must be right"** → The most dangerous misconception — confidence and accuracy are independent in LLMs

---

## Energy Management Tips

- **Minute 0–20 (GenAI section):** High energy — lots of recognition, familiar tools, Nepal examples get students engaged
- **Minute 20–40 (How LLMs work):** Energy tends to dip — use the live tokeniser demo and the bank attention example to maintain engagement
- **Minute 40–60 (Prompt engineering):** Re-energise with practical content — students lean forward when they realise they can immediately apply this
- If energy drops at any point: ask a show-of-hands question — *"Who has used ChatGPT this week?"* — breaks the passive watching

---

## After the Session

- Share the slide deck with students via email or class group
- Suggest one practice prompt as self-study: *"Take the worst prompt you have ever written to an LLM, rewrite it using the five components, and compare the output"*
- Next session: project presentations and course wrap-up
