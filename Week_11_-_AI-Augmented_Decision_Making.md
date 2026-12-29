<!-- Slide number: 1 -->

<img src="images/GoogleShape36p1.png" alt="Illustration of a neural network" width="509">

Deep Learning
Week 11 - AI-Augmented Decision Making

By:
Adam Mukharil Bachtiar & Dr. Ednawati Rainarli, S.Si., M.Si.

<!-- Slide number: 2 -->
Every day we make decisions with AI. But who actually decides?
‹#›

<!-- Slide number: 3 -->
# What Is a Decision?
A decision is more than a calculation.
Judgment

<img src="images/GoogleShape58p3.png" alt="Scales icon" width="40">

Decision ≠
Computation
Weighing options when there is no single right answer.
Values and preferences

<img src="images/GoogleShape61p3.png" alt="Heart icon" width="40">

What matters to the people affected by the decision.
Not every decision can be optimized. A model can calculate the options, but someone still has to choose.
Context and uncertainty

<img src="images/GoogleShape64p3.png" alt="Question mark icon" width="40">

Information is incomplete, and conditions change.
SO WHY USE COMPUTERS AT ALL?
The goal is not better algorithms, but better decisions.
‹#›

<!-- Slide number: 4 -->
# Era 1: Decision Support Systems
Computers start to help people decide, using rules and models written by people.
Era 1 · DSS
Era 2 · Intelligent DSS
Era 3 · AI-Augmented

HOW IT WORKS
LIMITS
Rule-based
Static

<img src="images/GoogleShape81p4.png" alt="Checklist icon" width="38">

<img src="images/GoogleShape91p4.png" alt="Clock icon" width="38">

The rules do not change by themselves.
Model-driven

<img src="images/GoogleShape83p4.png" alt="Calculator icon" width="38">

Not adaptive

<img src="images/GoogleShape94p4.png" alt="Refresh icon" width="38">

What-if analysis

<img src="images/GoogleShape85p4.png" alt="Branching arrows icon" width="38">

It does not learn from new data.
Depends on explicit assumptions

<img src="images/GoogleShape97p4.png" alt="Document icon" width="38">

Human is the full decision maker

<img src="images/GoogleShape87p4.png" alt="Person icon" width="38">

If an assumption is wrong, so is the output.
Key point: people wrote the rules, so people can read and question them.
‹#›

<!-- Slide number: 5 -->
# Era 2: Intelligent DSS
The system starts to learn from data instead of only following written rules.
Era 1 · DSS
Era 2 · Intelligent DSS
Era 3 · AI-Augmented

KEY CHANGE
NEW PROBLEM

<img src="images/GoogleShape113p5.png" alt="Brain icon" width="38">

Black box
Machine learning

<img src="images/GoogleShape119p5.png" alt="Crossed-out eye icon" width="38">

Hard to see why it gives an answer.
Models learn patterns from data to make predictions.

Humans start to lose control
Expert systems

<img src="images/GoogleShape122p5.png" alt="Hand icon" width="38">

<img src="images/GoogleShape115p5.png" alt="Book icon" width="38">

Not on paper, but in practice.
Intelligent DSS use patterns in data or knowledge from experts to support decisions.
Losing control means: the human still clicks the button, but no longer understands enough to correct the system.

‹#›

<!-- Slide number: 6 -->
# Era 3: AI-Augmented Decision Making
AI becomes a partner that supports human judgment, not a replacement for it.
Era 1 · DSS
Era 2 · Intelligent DSS
Era 3 · AI-Augmented

NEW ROLE OF AI
FOCUS
Advisor
Human-AI collaboration

<img src="images/GoogleShape142p6.png" alt="Speech bubble icon" width="38">

<img src="images/GoogleShape150p6.png" alt="People icon" width="38">

Gives recommendations with reasons.
Each side does what it does best.
Cognitive partner
Shared decision authority

<img src="images/GoogleShape145p6.png" alt="Handshake icon" width="38">

<img src="images/GoogleShape153p6.png" alt="Scales icon" width="38">

Helps people think, not only compute.
The human keeps the final say.
Augmentation ≠ Automation
Let’s Explore a Study Case →
‹#›

<!-- Slide number: 7 -->
# Study Case
A bank officer reviews Mr. Budi's home loan application.

ERA 1 · DSS
ERA 2 · INTELLIGENT DSS
ERA 3 · AI-AUGMENTED
SYSTEM SAYS
SYSTEM SAYS
SYSTEM SAYS
“Reject: salary is below Rp5 million.”
“Reject: risk 87%.”
“Risk 87%, mainly from 3 late payments.”
THE OFFICER
THE OFFICER
THE OFFICER
Knows the rule, so can question it.
Cannot see why, so tends to accept it.
Checks the reason: the late payments happened during a hospital stay. Approves.
Same officer, same button. What changes is how much the officer understands, and so how much control they keep.
‹#›

<!-- Slide number: 8 -->
# Augmentation vs Automation
One question tells them apart: who makes the final decision?

<img src="images/GoogleShape193p8.png" alt="Chip icon" width="53">

<img src="images/GoogleShape198p8.png" alt="Handshake icon" width="53">

AUTOMATION
AUGMENTATION
AI decides.
AI recommends.
A human decides.

Credit score 580 → application rejected automatically. No officer ever sees it.

Score 580, mainly from 3 late payments → the officer checks the reason and makes the call.
Rule of thumb: if the AI makes the final call, it is automation. If a human makes it with help from the AI, it is augmentation.
‹#›

<!-- Slide number: 9 -->
# Human-in-the-Loop
The human sits inside the loop, between the AI's recommendation and the final action.

<img src="images/GoogleShape213p10.png" alt="Database icon" width="48">

<img src="images/GoogleShape216p10.png" alt="Robot icon" width="48">

<img src="images/GoogleShape220p10.png" alt="Person icon" width="48">

<img src="images/GoogleShape223p10.png" alt="Conversation icon" width="48">

<img src="images/GoogleShape226p10.png" alt="Refresh icon" width="48">

Data
AI recommendation
Human judgment
Feedback
AI update
the loop repeats
THE HUMAN STILL

<img src="images/GoogleShape233p10.png" alt="Eye icon" width="38">

Interprets

<img src="images/GoogleShape235p10.png" alt="Checklist icon" width="38">

Evaluates

<img src="images/GoogleShape237p10.png" alt="Verified badge icon" width="38">

Makes the final decision
Why the loop matters: the officer's corrections flow back, so the system can improve instead of repeating the same mistake.
‹#›

<!-- Slide number: 10 -->
# Cognitive Risks of AI Decision Support
Working with AI can also make human thinking weaker.
DESIGN RESPONSE
Automation bias

<img src="images/GoogleShape248p11.png" alt="Warning icon" width="40">

The AI should explain its answer and prompt reflection, not only give an answer.
Following the AI because it is the AI.

Over-reliance

<img src="images/GoogleShape252p11.png" alt="Scales icon" width="40">

AI ADVISOR
Trusting the AI more than it deserves.
Recommendation: reject, because of 3 late payments. Was there a special reason for these delays?
Cognitive offloading

<img src="images/GoogleShape256p11.png" alt="Brain icon" width="40">

The question makes the officer stop and check, instead of clicking “agree”.
Letting the AI do the thinking.
‹#›

<!-- Slide number: 11 -->
# LLMs as AI Advisors
Many AI advisors today are large language models (LLMs).

WHAT AN LLM ADVISOR CAN DO
LOAN OFFICER

<img src="images/GoogleShape280p13.png" alt="Speech bubble icon" width="36">

Answer in plain language
Is Mr. Budi's home loan application eligible?

<img src="images/GoogleShape283p13.png" alt="Document icon" width="36">

Read documents
LLM ADVISOR
Based on the bank's policy, the monthly installment must stay below 30% of income. Mr. Budi's ratio is 34%, so it is not eligible yet.

<img src="images/GoogleShape286p13.png" alt="Wrench icon" width="36">

Call tools
Policies, reports, past cases. Calculators, databases, other systems.
But: where does an LLM's knowledge come from, and is it still up to date?
‹#›

<!-- Slide number: 12 -->
An LLM learned everything before training ended. What happens when the world changes the next day?
‹#›

<!-- Slide number: 13 -->
# An LLM Is Static
An LLM’s Knowledge Does Not Update Automatically
after training: the model never saw this

Training data collected
Model trained
Today
Text up to a certain date
Knowledge is stored in the weights
The bank changed its loan rule last month
THREE PROBLEMS
It cannot easily show where an answer comes from.
It may “hallucinate”: produce wrong content.
Knowledge can become outdated
1
2
3
So: ask about the new rule, and the LLM may answer with the old one, just as confidently.
‹#›
Lewis et al. (2020), Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks. NeurIPS.

<!-- Slide number: 14 -->
# What Is RAG?
Retrieval-Augmented Generation: let the model look things up before it answers.

Parametric memory
Non-parametric memory
RAG

<img src="images/GoogleShape336p16.png" alt="Brain icon" width="40">

<img src="images/GoogleShape341p16.png" alt="Open book icon" width="40">

The LLM itself
A searchable document index
+
=
The model reads relevant documents, then writes its answer.
Learned in training
Stored in the weights
Fixed after training
Searched at question time
Stored outside the model
Can be updated any time
Like an open-book exam. Gao et al. (2023) call it giving the model a “tailored textbook”.
When the rule changes: update the documents, not the model.
‹#›
Lewis et al. (2020), RAG for Knowledge-Intensive NLP Tasks. Gao et al. (2023), Retrieval-Augmented Generation for Large Language Models: A Survey.

<!-- Slide number: 15 -->
# How RAG Works
Prepare documents in advance. For each question, retrieve relevant passages and use them to generate an answer.

1
Indexing

<img src="images/GoogleShape375p18.png" alt="Figure 2 from Gao et al. (2023): a RAG example with indexing, retrieval and generation" width="716">

Split documents into short passages called chunks. Create a vector for each chunk and link it to the original text. If a policy changes, update its index entry.
2
Retrieval
Turn the question into a vector. Compare it with the stored vectors to find the best-matching chunks.
3
Generation
Give the LLM the question and the text of the selected chunks. The LLM uses these passages to write its answer.
Figure 2 from Gao et al. (2023): a RAG example with indexing, retrieval and generation.
‹#›

<!-- Slide number: 16 -->
How does the retriever decide which chunks are most similar to the question?
‹#›

<!-- Slide number: 17 -->
# Embeddings and Vector Search
During indexing, we store a vector for each chunk. During retrieval, we compare the question’s vector with those stored vectors
QUESTION
Text becomes a vector
1
“What is the maximum home loan tenor?”  →  [0.12, −0.80, 0.45, …]
During indexing, an embedding model turns each chunk into a vector. During retrieval, the same model turns the question into a vector.
| CHUNK IN THE DATABASE | SIMILARITY | SENT TO LLM? (k=2) |
| --- | --- | --- |
| “The maximum tenor for a home loan is 20 years.” | 0.82 | Yes, Rank 1 |
| “Home loan promo! Apply for a home loan today.” | 0.79 | Yes, Rank 2 |
| “Employees get 12 days of annual leave.” | 0.12 |  |
Similar meaning, close vectors
2
The retriever compares the question’s vector with each stored vector using cosine similarity.
Take the top-k
3
The highest-scoring chunks go to the LLM.
Illustrative numbers. Similarity here is cosine similarity.
Notice row 2: it scores high because it repeats “home loan”, not because it has the answer. We come back to this.
‹#›
Dense vector index: Lewis et al. (2020). k-nearest-neighbour search with cosine similarity: Sawarkar et al. (2024).

<!-- Slide number: 18 -->
# Hands-on: Build a Small RAG
Notebook sections 1 and 2, about 20 minutes.
1
Load the Bank Arunika documents: policies, Mr. Budi's file, reviews.
Can our AI advisor answer from the bank's own documents?
2
Split them into chunks and turn each chunk into a vector.
3
Retrieve the chunks closest to a question.
4
Compare the answer without RAG and with RAG. Check the sources.
‹#›
[Notebook and Documents]

<!-- Slide number: 19 -->
# When to Use RAG?
RAG, prompt engineering and fine-tuning solve different problems.

<img src="images/GoogleShape435p19.png" alt="Figure 4 from Gao et al. (2023): RAG compared with other optimization methods" width="688">

FOR OUR LOAN ADVISOR
“What is the current rule?”
Facts that change → RAG
“Answer in the bank's formal tone.”
Behaviour, style → fine-tuning
“Summarize this application.”
General skill → prompt engineering
Prompt engineering and fine-tuning were covered in earlier weeks.
Figure 4 from Gao et al. (2023): RAG compared with other optimization methods.
‹#›

<!-- Slide number: 20 -->
We gave the model the right book. Why can the answer still be wrong?
‹#›

<!-- Slide number: 21 -->
# RAG Can Still Be Wrong
Five places where a RAG answer can go wrong. We look at each one next.

<img src="images/GoogleShape462p21.png" alt="Speech bubble icon" width="44">

<img src="images/GoogleShape465p21.png" alt="Magnifying glass icon" width="44">

<img src="images/GoogleShape468p21.png" alt="Document icon" width="44">

<img src="images/GoogleShape471p21.png" alt="Robot icon" width="44">

<img src="images/GoogleShape474p21.png" alt="Conversation icon" width="44">

Question
Retriever
Retrieved documents
LLM
Answer
1
at: Retriever
2
at: Documents
3
at: Documents
4
at: LLM
5
at: Documents
Retriever bias
Factual bias
Insufficient context
Lost in the middle
Relevant but wrong
Picks the wrong document
The documents tell one side
Relevant, but not enough
The answer is there, but missed
The document itself is wrong
‹#›

<!-- Slide number: 22 -->
# Retriever Bias
The retriever can rank a document high for the wrong reasons.
1
Failure 1 of 5

<img src="images/GoogleShape508p22.png" alt="Figure 2 from Fayyaz et al. (2025): which words of a document drive the retriever's score" width="772">

Figure 2 from Fayyaz et al. (2025): which words of a document drive the retriever's score.
EXAMPLE
<10%
−34 pts

“Who is the publisher of Assassin's Creed Unity?”

<img src="images/GoogleShape519p22.png" alt="Higher score: short passage without the publisher. Lower score: passage with the answer in the middle" width="482">

When several biases were combined, the retrievers selected the passage containing the answer in fewer than 10% of test cases.

GPT-4o’s accuracy fell from 64.8% without a document to 30.8% with a document containing a false answer.
Fayyaz et al. (2025), Collapse of Dense Retrievers: Short, Early, and Literal Biases Outranking Factual Evidence. ACL 2025.
‹#›

<!-- Slide number: 23 -->
# Factual Bias
The documents can be real and still not show the full picture.
2
Failure 2 of 5
1 of 34
EXAMPLE
“What do customers think of our new home loan app?”
major RAG benchmarks tests opinion synthesis.
All 100 reviews

60 positive

40 complaints
The authors argue that RAG assumes every question has one correct answer. That works for facts, not for opinions.
Top-5 retrieved

5 positive, 0 complaints
Position paper: an argument, not an experiment.

RAG answer: “Customers love the new app.”
‹#›
Agrawal et al. (2026), Retrieval-Augmented Generation Must Move Beyond Factual Grounding to Represent Diverse Opinions. arXiv preprint.

<!-- Slide number: 24 -->
# Sufficient Context
A document can be on-topic and still not contain enough to answer.
3
Failure 3 of 5

<img src="images/GoogleShape562p24.png" alt="Figure 1 (left) from Joren et al. (2025): examples of sufficient and insufficient context" width="367">

Relevant ≠ Sufficient
Large models (Gemini, GPT, Claude) answer well when the context is sufficient, but often answer wrongly instead of abstaining when it is not.
Smaller open models often hallucinate or abstain, even when the context is sufficient.
IN OUR EXAMPLE

<img src="images/GoogleShape570p24.png" alt="Retrieved text compared with the information needed to decide. Best answer: not enough information to decide" width="741">

Figure 1 (left) from Joren et al. (2025).
‹#›
Joren et al. (2025), Sufficient Context: A New Lens on Retrieval Augmented Generation Systems. ICLR 2025.

<!-- Slide number: 25 -->
# Lost in the Middle
The answer is in the prompt, but the LLM does not use it.
4
Failure 4 of 5
Start and end are used well. The middle is often missed.

<img src="images/GoogleShape581p25.png" alt="Figure 1 from Liu et al. (2024): accuracy by position of the document with the answer" width="453">

Accuracy is highest when the relevant document is first or last: a U-shaped curve.
It also happens in models built for long contexts.
With the answer in the middle, GPT-3.5-Turbo did worse than with no documents.
IN OUR EXAMPLE: 20 POLICY CHUNKS SENT TO THE LLM

<img src="images/GoogleShape590p25.png" alt="20 policy chunks in a row, with the chunk about the guarantor in the middle" width="620">

Answer: “Bring payslips and ID.” No guarantor.

For RAG: more chunks is not always better. Their order matters too.
Figure 1 from Liu et al. (2024). Red line: no documents at all.
‹#›
Liu et al. (2024), Lost in the Middle: How Language Models Use Long Contexts. TACL, 12.

<!-- Slide number: 26 -->
# Relevant but Wrong
When the document is wrong, the LLM often follows it anyway.
5
Failure 5 of 5
>60%
EXAMPLE
“What is the maximum installment ratio?”
of the time, LLMs adopted wrong retrieved content over their own correct knowledge.

Retrieved: last year's policy, “The ratio must not exceed 40%.”
The further the change from the truth, the less often it was adopted.
The weaker the model's own knowledge, the more it followed the document.
Current rule: 30%. The LLM's own memory also says 30%.
RAG answer: “40%”, with a source attached.
1,200+ questions in six domains (e.g. drug dosages, Olympic records), answers in the documents changed on purpose.
‹#›
Wu, Wu & Zou (2024), ClashEval: Quantifying the Tug-of-War between an LLM's Internal Prior and External Evidence. NeurIPS 2024.

<!-- Slide number: 27 -->
# Knowledge Conflict
What happens when the document and the model's memory disagree?
conflict
Contextual knowledge
Parametric knowledge

<img src="images/GoogleShape621p27.png" alt="Document icon" width="48">

<img src="images/GoogleShape624p27.png" alt="Brain icon" width="48">

what the retrieved document says
what the model learned in training
DIRECTION 1
DIRECTION 2
Follows the wrong document
Ignores the right document
The policy says 40%, so the model says 40%, even though it knew 30%.
The text is edited to say the US fought Taiwan in World War I. The model still answers “Germany”.
Wu et al. (2024)
Longpre et al. (2021)
Neither rule is safe: “always trust the document” fails in direction 1, “always trust memory” fails in direction 2.
‹#›
Longpre et al. (2021), Entity-Based Knowledge Conflicts in Question Answering. EMNLP. Wu, Wu & Zou (2024), ClashEval. NeurIPS.

<!-- Slide number: 28 -->
We know where RAG can go wrong. But how do we check if an answer is right?
‹#›

<!-- Slide number: 29 -->
# Faithful vs Factual
Two different questions about an answer. They do not always agree.
Faithful
Factual
Does the answer match the given document?
Does the answer match the real world?
| DOCUMENT SAYS | LLM ANSWERS | FAITHFUL? | FACTUAL? |
| --- | --- | --- | --- |
| 30% (current rule) | 30% | ✓ Yes | ✓ Yes |
| 40% (old rule) | 40% | ✓ Yes | ✗ No |
| 30% (current rule) | 40% | ✗ No | ✗ No |
Row 2 is the trap: a source makes an answer faithful, not true.
‹#›
Huang et al. (2025), A Survey on Hallucination in Large Language Models. ACM TOIS: factuality vs faithfulness hallucination.

<!-- Slide number: 30 -->
# Measuring RAG with RAGAS
Three scores for three parts of the pipeline, without human-labelled answers.
Context relevance
Faithfulness
Answer relevance
Are the retrieved chunks focused on the question?
Can every claim in the answer be found in the context?
Does the answer address the question?
Low if the loan rule comes with an HR leave policy.
Low if the document says 30%, the LLM says 40%.
Low if asked for the ratio, the LLM explains what a home loan is.

<img src="images/GoogleShape683p29.png" alt="F = |V| / |S|" width="126">

S = claims an LLM extracts from the answerV = claims the context supports
Careful: the old rule says 40%, the answer says 40% → faithfulness is high, the answer is wrong.
‹#›
Es et al. (2024), RAGAs: Automated Evaluation of Retrieval Augmented Generation. EACL 2024 (System Demonstrations).

<!-- Slide number: 31 -->
# When to Double-Check: Uncertainty
Ask the same question several times. If the meaning keeps changing, the AI is unsure.
| 5 ANSWERS | H | MEANING |
| --- | --- | --- |
| 30, 30, 30, 30, 30 % | 0 | Sure |
| 30, 30, 30, 40, 40 % | 0.67 | Somewhat unsure |
| 25, 30, 35, 40, 50 % | 1.61 | Very unsure → check |
1
Ask the same question 5 times
2
Group answers with the same meaning
3
Measure how spread out the groups are

<img src="images/GoogleShape701p30.png" alt="H = -sum over k of p_k log p_k" width="310">

“Maximum ratio: 40%.” The AI is unsure about this answer. Check the policy before deciding.

<img src="images/GoogleShape705p30.png" alt="Warning icon" width="42">

pₖ = share of answers with meaning k
Limit: an AI can repeat the same wrong answer every time. No warning does not mean the answer is correct.
‹#›
Farquhar et al. (2024), Detecting Hallucinations in Large Language Models Using Semantic Entropy. Nature, 630.

<!-- Slide number: 32 -->
# Other RAG Architectures
Each one answers a weakness of basic RAG. A short introduction, not a deep dive.

<img src="images/GoogleShape717hffdb46122193b2d_5_0.png" alt="Branching arrows icon" width="42">

<img src="images/GoogleShape723hffdb46122193b2d_5_0.png" alt="Hierarchy icon" width="42">

<img src="images/GoogleShape729hffdb46122193b2d_5_0.png" alt="Filter icon" width="42">

<img src="images/GoogleShape735hffdb46122193b2d_5_0.png" alt="Connected blocks icon" width="42">

Hybrid RAG
GraphRAG
Corrective RAG
Agentic RAG
Problem: One search method misses documents.
Problem: Questions about a whole collection, e.g. “What are the main themes?”
Problem: Retrieved documents are not relevant.
Problem: One search is not enough.
Combine keyword search (BM25) with vector search.
An LLM builds a knowledge graph of entities, groups related ones and summarizes each group. Answers combine these summaries.
An evaluator labels them Correct, Ambiguous or Incorrect. Incorrect → discard and use web search.
An agent decides when, what and how to retrieve, using planning, reflection and tools.
Sawarkar et al. (2024)
Edge et al. (2024)
Yan et al. (2024), CRAG
Singh et al. (2025)
Note: CRAG checks relevance, not truth, so last year's 40% rule can still pass. “Hybrid RAG” is also used for graph + vector search (Sarmah et al., 2024).
‹#›

<!-- Slide number: 33 -->
RAG lets the AI read. But what if the advisor also needs to check, calculate or act?
‹#›

<!-- Slide number: 34 -->
# From RAG to Tool Calling
An analogy to connect the two ideas.

<img src="images/GoogleShape756p32.png" alt="Brain icon" width="77">

<img src="images/GoogleShape760p32.png" alt="Open book icon" width="77">

<img src="images/GoogleShape764p32.png" alt="Wrench icon" width="77">

LLM = the brain
RAG = the book
Tool calling = the hands
Understands the question and writes the answer.
Looks up the loan policy before answering.
Checks Mr. Budi's credit record through an API and calculates the installment.
RAG helps the LLM know. Tool calling helps the LLM act.
‹#›
Analogy built on Xi et al. (2023): an LLM agent has a brain, perception and action. Gao et al. (2023) compare RAG to a “tailored textbook”.

<!-- Slide number: 35 -->
# AI Advisors That Use Tools
An LLM agent can call external tools to get information it does not have.
LLM agents can call external tools by generating an API call (Schick et al., 2023). Tools give the agent information it does not already have, such as real-time data or outside systems (Albada, 2025).

<img src="images/GoogleShape779h579bf809fa0174ed_0_0.png" alt="Examples of external tools: calculator, databases, search engines, APIs" width="421">

<img src="images/GoogleShape778h579bf809fa0174ed_0_0.png" alt="Diagram: how a tool-using LLM agent works" width="706">

‹#›
Schick et al. (2023), Toolformer. NeurIPS 36. Albada (2025), Building Applications with AI Agents. O'Reilly Media.

### Notes:
First, how does a tool-using LLM agent work? Schick and colleagues showed that language models can learn to call external tools by generating an API call. Tools give the agent information it does not already have, such as real-time data or access to other systems. The flow on the left has four steps. The user sends a question. The agent calls a tool. The tool returns a result. And the agent writes the final answer. On the right are examples of tools: a calculator, a database, a search engine, or any API. In our bank example, the advisor would call the credit database to get Mr. Budi's record, and then write its recommendation. In AI-augmented decision making, an agent like this plays the role of the advisor.

<!-- Slide number: 36 -->
# Tool Called, Result Ignored
In the experiment, the tool result was replaced with a wrong value on purpose.
Question

<img src="images/GoogleShape789p35.png" alt="Speech bubble icon" width="42">

WHAT HAPPENED?
Which country is Shanghai Normal University in?
The tool was called and its result received, but the agent ignored it.
Call tool

<img src="images/GoogleShape793p35.png" alt="Wrench icon" width="42">

lookup("Shanghai Normal University", "country")
WHY IT MATTERS
Here the model was right and the tool was wrong. In real use the tool is often right, and a human who sees only “China” cannot tell which source won.
Tool result

<img src="images/GoogleShape797p35.png" alt="Database icon" width="42">

Lesotho
← replaced with a wrong value
Model's final answer

<img src="images/GoogleShape802p35.png" alt="Robot icon" width="42">

China
← does not match the tool result
‹#›
Experiment: Qwen2.5-3B, factual knowledge, with-tool condition. Failure type "Result-Ignore": Soni (2026), ToolFailBench.

<!-- Slide number: 37 -->
# Hidden States and Linear Probes
Two ways of looking inside the model, without changing it.
Hidden state  h
Qwen2.5-3B
What one layer outputs: a vector of 2,048 numbers in this model. Not the layer itself.
Layer 36
⋮
Linear probe

Linear probe
copy of h
A simple linear classifier (e.g. logistic regression) that predicts a label from h:
Layer 31
“Will it ignore the tool?”

<img src="images/GoogleShape837p38.png" alt="P(label given h) = sigma(w^T h + b)" width="306">

⋮
Layer 1
The LLM is not changed. The probe only reads a copy of h.
question + tool result in
‹#›
Linear probe as used by Marks & Tegmark (2024). Model: Qwen2.5-3B Instruct, 36 layers, model dimension 2,048.

<!-- Slide number: 38 -->
# Probe Results Across Layers
How well can factual knowledge be read from the model's hidden states?

<img src="images/GoogleShape850p41.png" alt="Line chart of probe AUROC across layers" width="710">

Factual knowledge is easier to read in later layers.
0.72 → 0.86
AUROC from layer 0 to layer 29 (blue line). 0.5 = random guess, 1.0 = perfect.
≈ 0.5
Shuffled labels stay near random: the probe is not just memorizing.
‹#›
Experiment: Qwen2.5-3B, factual knowledge (linear probe).

<!-- Slide number: 39 -->
# From Reading to Changing: Steering
If a direction in h means “follow the tool”, can we push the model along it?
WITHOUT STEERING

<img src="images/GoogleShape865p42.png" alt="h_new = h + alpha v" width="353">

Tool: Lesotho
Layer 31: h
“China”
v
steering vector: the direction learned in the experiment
α
strength: how far to push, positive or negative
WITH STEERING (GOAL)
where to add it: layer 31, where a second probe read "follow or reject the tool" best (AUROC 0.95)
Tool: Lesotho
Layer 31: h + αv
“Lesotho”
layer
Still inference: the model's weights do not change. Turn steering off, and it behaves as before.
‹#›
Activation steering in general: Rimsky et al. (2024), Steering Llama 2 via Contrastive Activation Addition. ACL. Experiment: Qwen2.5-3B (addition steering).

<!-- Slide number: 40 -->
# Steering Results
Does pushing along the learned direction change the model's behaviour?

<img src="images/GoogleShape896p44.png" alt="Line chart of steering results" width="554">

|  | UNFAITHFUL → FAITHFUL | FAITHFUL → UNFAITHFUL |
| --- | --- | --- |
| α | +0.60 | −0.30 |
| Learned vector | 51.8% | 27.4% |
| Random vector | 20.5% | 4.1% |
The effect is much stronger along the learned direction than along a random one.
‹#›
Experiment: Qwen2.5-3B, factual knowledge (addition steering). Flip rate = share of answers that change behaviour.

<!-- Slide number: 41 -->
# What This Means for AI-Augmented Decisions
The project's findings, mapped to the ideas of this lecture.

<img src="images/GoogleShape908p45.png" alt="Inspect icon" width="53">

<img src="images/GoogleShape912p45.png" alt="Warning icon" width="53">

<img src="images/GoogleShape916p45.png" alt="Shield icon" width="53">

Opening the black box
Still early
A basis for guardrails
A probe reveals a process hidden behind the final answer.
One small model, factual questions only. Results may differ elsewhere.
Steering can change behaviour: a possible tool for human oversight.
Calling a tool is not the same as following it.
‹#›
Experiment: Qwen2.5-3B, factual knowledge.

<!-- Slide number: 42 -->
If an AI can ignore evidence and still sound sure, who is responsible for the decision?
‹#›

<!-- Slide number: 43 -->
# Responsible AI
Four dimensions that every AI-supported decision should meet.

<img src="images/GoogleShape936p47.png" alt="Scales icon" width="48">

<img src="images/GoogleShape940p47.png" alt="Eye icon" width="48">

<img src="images/GoogleShape944p47.png" alt="Verified badge icon" width="48">

<img src="images/GoogleShape948p47.png" alt="Person icon" width="48">

Fairness
Transparency
Accountability
Human oversight
Similar applicants get similar treatment.
People can see how a recommendation was made.
A named person or team answers for the decision.
A human can check, correct and stop the AI.

Ethics is not an add-on feature, but a design principle.
‹#›

<!-- Slide number: 44 -->
# Case Examples
The same pattern in three domains: AI advises, a human decides, RAG supplies the documents.

<img src="images/GoogleShape961p49.png" alt="Stethoscope icon" width="48">

<img src="images/GoogleShape966p49.png" alt="Bank icon" width="48">

<img src="images/GoogleShape971p49.png" alt="Chart icon" width="48">

Clinical decision support
Credit scoring at a bank
Strategic planning
AI predicts disease risk and recommends therapy. The doctor makes the final, high-stakes decision.
AI predicts creditworthiness. The officer evaluates and decides. Fairness and bias are key.
AI forecasts and simulates scenarios. Managers choose a long-term strategy.
RAG retrieves: clinical guidelines
RAG retrieves: the current loan policy
RAG retrieves: market and internal reports
‹#›

<!-- Slide number: 45 -->
# Questions for Reflection
1
What is the difference between AI-augmented decision making and a classic DSS?
2
What are the challenges in implementing AI-augmented decision making?
3
Find another AI-ADM case. Who makes the final decision? Where does the AI do its task, and could a human do it? Where is the interaction loop, and what are the ethical guardrails?
4
If a RAG answer comes with a source, can the decision be made right away? Why or why not?

‹#›

<!-- Slide number: 46 -->
# Self Reflection: Review the AI Credit Advisor
Test the AI credit advisor with your own questions, fix one failure you find, and write a short recommendation to management.
The tasks and points are explained in the notebook.
Assignment notebook: Self_Reflection.ipynb
‹#›

<!-- Slide number: 47 -->
# References
Agrawal, A., et al. (2026). Retrieval-augmented generation must move beyond factual grounding to represent diverse opinions. arXiv:2604.12138.
Edge, D., et al. (2024). From local to global: A graph RAG approach to query-focused summarization. arXiv:2404.16130.
Es, S., James, J., Espinosa-Anke, L., & Schockaert, S. (2024). RAGAs: Automated evaluation of retrieval augmented generation. EACL (System Demonstrations).
Farquhar, S., Kossen, J., Kuhn, L., & Gal, Y. (2024). Detecting hallucinations in large language models using semantic entropy. Nature, 630, 625–630.
Fayyaz, M., Modarressi, A., Schütze, H., & Peng, N. (2025). Collapse of dense retrievers: Short, early, and literal biases outranking factual evidence. ACL.
Gao, Y., et al. (2023). Retrieval-augmented generation for large language models: A survey. arXiv:2312.10997.
Huang, L., et al. (2025). A survey on hallucination in large language models. ACM Transactions on Information Systems.
Joren, H., Zhang, J., Ferng, C.-S., Juan, D.-C., Taly, A., & Rashtchian, C. (2025). Sufficient context: A new lens on retrieval augmented generation systems. ICLR.
Lewis, P., et al. (2020). Retrieval-augmented generation for knowledge-intensive NLP tasks. NeurIPS 33.
Liu, N. F., et al. (2024). Lost in the middle: How language models use long contexts. TACL, 12, 157–173.
Longpre, S., et al. (2021). Entity-based knowledge conflicts in question answering. EMNLP.
Marks, S., & Tegmark, M. (2024). The geometry of truth. arXiv:2310.06824.
Rimsky, N., et al. (2024). Steering Llama 2 via contrastive activation addition. ACL.
Sarmah, B., et al. (2024). HybridRAG: Integrating knowledge graphs and vector retrieval augmented generation. arXiv:2408.04948.
Sawarkar, K., Mangal, A., & Solanki, S. R. (2024). Blended RAG: Improving RAG accuracy with semantic search and hybrid query-based retrievers. IEEE MIPR.
Singh, A., Ehtesham, A., Kumar, S., & Khoei, T. T. (2025). Agentic retrieval-augmented generation: A survey on agentic RAG. arXiv:2501.09136.
Soni, H. (2026). ToolFailBench: Diagnosing tool-use failures in LLM agents. arXiv:2607.04686. ICML 2026 Workshops.
Wu, K., Wu, E., & Zou, J. (2024). ClashEval: Quantifying the tug-of-war between an LLM's internal prior and external evidence. NeurIPS (Datasets and Benchmarks).
Xi, Z., et al. (2023). The rise and potential of large language model based agents: A survey. arXiv:2309.07864.
Yan, S.-Q., Gu, J.-C., Zhu, Y., & Ling, Z.-H. (2024). Corrective retrieval augmented generation. arXiv:2401.15884.
‹#›