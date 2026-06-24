## Background
Readability and text simplification is about making text easier to read. Think of taking a Wikipedia article and rewriting it in simpler language (that's what Vikidia is; a simpler Wikipedia). The question is: **how do you measure whether a simplified text is actually better or easier?**

The problem is that current ways of evaluating readability are a bit of a black box. They give you a number they but don't tell you why a text is hard or easy to read.

Explainable AI (XAI) is about opening up that black box. Methods like Integrated Gradients look at a model's prediction and ask: which words or features most influenced this score? So instead of just "this text scores 60 on readability", you'd get "this text scores 60 mainly because of these long sentences and this complex vocabulary".

LLM-as-judge is where you use a large language model to evaluate text quality, rather than a traditional metric. The question this project asks is:

> Can you trust that judgement, and can you explain why it gives the scores it does?

## Notes
### **N**atural **L**anguage **P**rocessing (**NLP**)

NLP is the field of AI that focuses on getting computers to understand, interpret, and work with the human language. It covers a huge range of tasks:
* Translating languages,
* Summarising text,
* Answering questions,
* Detecting sentiment, and in the case of this project
* Analysing how complex a piece of text is and what would need to change to simplify it.

To do any of this, a model first needs to convert text into something it can actually process. This starts with:
* **Tokenisation**: Splitting text into chunks (usually words or parts of words) and
* **Embeddings**: Which convert those chunks into numbers that capture meaning

Words with similar meanings end up with similar numbers, a bit like giving every word a coordinate on a map where similar words sit closer together.

Modern NLP is dominated by **transformers **; a type of neural network that's particularly good at understanding language because it looks at all the words in a sentence at once rather than one at a time. **BERT **is a specific transformer model pre-trained on massive amounts of text so it already "understands" language before you apply it to a specific task. **Fine-tuning** is then the process of taking that pre-trained model and training it further on your specific dataset so it gets good at your specific task.

When evaluating how well a model performs, two common measures are:
* **Accuracy **: The percentage of correct predictions, and
* **F1 Score**: Which is more nuanced. It balances how many correct predictions the model made against how many it missed. F1 matters more when some categories appear far less often than others in the data.

In the context of this project: **sentences from** the **corpora are tokenised and embedded before** the **model analyses** their **complexity**. **mBERT **(the multilingual version of BERT) was fine-tuned on the Scottish Government corpus to predict which simplification strategy a sentence needs, achieving **70% accuracy** and a **72%** weighted **F1 score**. In this case F1 being the more meaningful measure given the imbalance across simplification strategy categories in the dataset.

### Reading Between the Lines: A dataset and a study on why some texts are tougher than others
**What's it about?**

People with intellectual disabilities have a legal right to access information, but a lot of public text is too complex for them. This paper looks at how we can use AI to understand what makes text hard to read and what needs to change to simplify it.

**The Dataset**

They built a dataset from real public documents: things like Scottish Government health leaflets and political manifestos, paired with their "Easy to Read" (E2R) versions. Each sentence pair was annotated with a label describing what kind of simplification was applied. They also came up with 9 macro-strategies for simplification, things like:
* **Synonymy**: Swapping a complex word for a simpler one
* **Explanation**: Spelling out something that was implied
* **Omission**: Cutting out unnecessary words or sentences
* **Modulation**: Breaking one long sentence into several shorter ones
* **Syntactic Changes**: Restructuring the grammar of a sentence

**The Model**

They fine-tuned four transformer models (two BERT variants, two RoBERTa variants) to predict which simplification strategy a sentence needs. The best performer was mBERT (multilingual BERT), hitting 70% accuracy; well above the baseline of 24.5%. Interestingly, bigger models didn't automatically do better.

**The XAI Part**

Using Integrated Gradients (via Captum), they looked at which words the model flagged as complex. They then checked whether those same words were removed in the human-simplified versions. Result: 67% of the words the model identified as complex were actually removed by human editors, suggesting the model is picking up on the right signals.

For example, in the sentence _"Provide financially sustainable care, giving security and stability to people and their carers"_ the model flagged _"sustainable"_, _"security"_, and _"stability"_ as the main complexity drivers, while _"and"_, _"to"_, _"their"_ scored near zero.

**Why it Matters**

This paper is essentially the starting point for the internship. It shows that XAI (specifically IG) can identify complexity triggers that align with what human editors actually do. The project asks whether this can be scaled into a proper evaluation framework, and whether LLMs can do a similar job as judges.