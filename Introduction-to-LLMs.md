# 🚀✨ Workshop: Introduction to Large Language Models (LLMs) ✨🚀

## 🎯 Goal
🤖 Understand what a Large Language Model (LLM) is and how it can be used for text generation, question answering, and more, using Python. No prior experience needed—just bring your curiosity! 🚀

---

## 📌 What You Will Learn 🧠💡
- ✅ What is a Large Language Model (LLM)?  
- ✅ How do LLMs work?  
- ✅ How to use pre-trained LLMs for text generation  
- ✅ How to use LLMs for answering questions  
- ✅ Hands-on coding with Google Colab  
- ✅ Basics of Hugging Face library for LLMs  

---

## 🤖 1. What is a Large Language Model (LLM)?
### 🧠 Understanding LLMs in Simple Terms
A **Large Language Model (LLM)** is a type of AI model that can understand and generate human-like text. It learns by analyzing huge amounts of text data, recognizing patterns, and predicting words based on context.

### 📌 Real-World Examples:
- ✅ Chatbots like Siri, Google Assistant, ChatGPT 🗣️  
- ✅ AI-powered writing assistants (Grammarly, Jasper AI) ✍️  
- ✅ Search engines predicting your queries 🔍  
- ✅ AI-generated stories and essays 📖  

<img src="https://miro.medium.com/v2/resize:fit:2000/1*NJktkZVJbpG0nvGuU2AI5Q.png" alt="Self-Service System" width="500">

📌 Image Source: <a href="https://medium.com/data-science-at-microsoft/how-large-language-models-work-91c362f5b78f" target="_blank">How Large Language Models work</a>  

---

## 🔥 2. How LLMs Work
### 🛠️ How Do LLMs Generate Text?
#### 📚 Training on Large Datasets  
LLMs are trained on **billions of words** from books, articles, and websites.

#### 🔍 Predicting the Next Word  
When given a sentence, the model predicts the most likely next word.

#### ✍️ Generating Coherent Responses  
By repeating this process, it forms complete sentences that make sense.

📌 **Example: How AI predicts text**
Input: "The sky is" Predicted Output: "blue because of the way light scatters."

💡 *Quick Thought: Where else do you see AI predicting text? Jot down your ideas! 📝*

---

## 🔧 3. Hands-on: Using a Pre-Trained LLM

### 💻 Step 1: Open Google Colab
1️⃣ Open [Google Colab](https://colab.research.google.com/)  
2️⃣ Click **+ New Notebook**  

### 📚 Step 2: Import Required Libraries
1️⃣ Click **+ Code** in the top left to add a new code cell.  
2️⃣ Copy and paste the following code into the new code cell.  
Explanation of Code: <a href="https://chatgpt.com/share/67caf38c-8f0c-8004-9dff-1b2441a14b83" target="_blank">ChatGPT Link</a>

```python
from transformers import pipeline  # Import pipeline from Hugging Face for easy LLM use
```
▶ Run the code(Click the play button ▶)

### 🧠 Step 3: Load a Pre-Trained LLM
💡 We will use GPT-2, a popular model that generates human-like text.    
1️⃣ Click **+ Code** in the top left to add a new code cell.  
2️⃣ Copy and paste the following code into the new code cell.  
Explanation of Code: <a href="https://chatgpt.com/share/67caf3f2-c6ac-8004-a5d5-a34e8a75b783" target="_blank">ChatGPT Link</a>

```python
# Define the task as text generation
task = 'text-generation'

# Specify the model to be used
model_name = 'gpt2'

# Load the pre-trained model for text generation
generator = pipeline(task, model=model_name)
```
▶ Run the code

### 📝 Step 4: Generate Text Using the LLM    
1️⃣ Click **+ Code** in the top left to add a new code cell.  
2️⃣ Copy and paste the following code into the new code cell.  
Explanation of Code: <a href="https://chatgpt.com/share/67caf460-e874-8004-a418-040789cda3cf" target="_blank">ChatGPT Link</a>
```python
# Define the input text prompt
prompt_text = "Once upon a time, in a faraway land, there was a magical forest."

# Set the maximum length for generated text
max_length = 100

# Generate text based on the given prompt
output = generator(prompt_text, max_length=max_length)

# Extract and print the generated text
generated_text = output[0]['generated_text']
print(generated_text)
```
▶ Run the code

📌 Expected Output:
The model will continue the sentence, creating a short AI-generated story! 📖

🎯 Exercise: Try changing the prompt to something funny or mysterious! 🔥

---
## 🤖 4. Using LLMs for Question Answering
💡 LLMs can also answer questions based on a given context!    
1️⃣ Click **+ Code** in the top left to add a new code cell.  
2️⃣ Copy and paste the following code into the new code cell.  
Explanation of Code: <a href="https://chatgpt.com/share/67caf4c1-cfe4-8004-b55c-20ed9f92f25c" target="_blank">ChatGPT Link</a>

```python
# Define the task as question answering
task_qa = 'question-answering'

# Specify the model to be used
qa_model_name = 'distilbert-base-uncased-distilled-squad'

# Load the pre-trained model for question answering
qa_pipeline = pipeline(task_qa, model=qa_model_name)

# Define the context for the question
context_text = """
Hugging Face is a company that provides tools and models for natural language processing.
Their library, Transformers, is widely used in AI.
"""

# Define the question
question_text = "What does Hugging Face do?"

# Use the model to answer the question based on the context
result = qa_pipeline(question=question_text, context=context_text)

# Extract and print the answer
answer_text = result['answer']
print("Answer:", answer_text)
```
▶ Run the code

📌 Expected Output: Hugging Face provides tools and models for natural language processing.

---

## 🎯 5. Wrap-Up & Next Steps
🎉 Congratulations! Today you learned how to:

- ✅ Use LLMs for text generation ✍️
- ✅ Use LLMs for question answering 💬
- ✅ Work with Hugging Face models 🤖

🚀 **Next Workshop:** [📚 LLM + RAG (AI-Powered Search)](https://github.com/DrAlzahrani/HPC-AI-Resources/wiki/personal-computer-llm-rag)

🔗 Additional AI Resources 📚

- [Hugging Face Transformers Documentation](https://huggingface.co/docs) – Learn how to use pre-trained LLMs with Hugging Face.
- [Google Colab Guide](https://colab.research.google.com/) – A free cloud-based Jupyter Notebook for running AI experiments.
- [Hugging Face Course](https://huggingface.co/learn/nlp-course/en/chapter1/1) – A beginner-friendly introduction to NLP and LLMs.
- [Microsoft Learn: Get Started with AI Fundamentals](https://learn.microsoft.com/en-us/training/modules/get-started-ai-fundamentals/) – A structured introduction to AI concepts, great for beginners.
- [Intro to LLMs (YouTube)](https://www.youtube.com/watch?v=DP0vZ0cE8bg) – A short beginner-friendly video explaining how LLMs work.
- [OpenAI GPT Models](https://platform.openai.com/docs/) – Official documentation for GPT models, including usage examples.
- [Deep Learning with Python – Francois Chollet](https://www.amazon.com/Deep-Learning-Python-Francois-Chollet/dp/1617294438) – A great book on deep learning fundamentals with hands-on coding exercises.
- [Fast.ai’s Practical Deep Learning for Coders](https://course.fast.ai/) – A beginner-friendly course on deep learning.

🎉 Keep learning AI, and see you at the next workshop! 🚀