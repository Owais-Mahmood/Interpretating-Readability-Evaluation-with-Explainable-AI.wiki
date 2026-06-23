## Background
Readability and text simplification is about making text easier to read. Think of taking a Wikipedia article and rewriting it in simpler language (that's what Vikidia is; a simpler Wikipedia). The question is: **how do you measure whether a simplified text is actually better or easier?**

The problem is that current ways of evaluating readability are a bit of a black box. They give you a number they but don't tell you why a text is hard or easy to read.

Explainable AI (XAI) is about opening up that black box. Methods like Integrated Gradients look at a model's prediction and ask: which words or features most influenced this score? So instead of just "this text scores 60 on readability", you'd get "this text scores 60 mainly because of these long sentences and this complex vocabulary".

LLM-as-judge is where you use a large language model to evaluate text quality, rather than a traditional metric. The question this project asks is:

> Can you trust that judgement, and can you explain why it gives the scores it does?

## Papers
### Reading Between the Lines: A dataset and a study on why some texts are tougher than others