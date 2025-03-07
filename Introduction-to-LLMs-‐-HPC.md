# 🚀✨ Workshop: Introduction to Large Language Models (LLMs) on HPC ✨🚀  

## 🎯 Goal  
🤖 Understand what a **Large Language Model (LLM)** is and how it can be used for text generation, question answering, and more, using **HPC and JupyterLab**. No prior experience needed—just bring your curiosity! 🚀  

---

## 📌 What You Will Learn 🧠💡  
✅ How to access and navigate **CSUSB HPC & JupyterLab** 🖥️  
✅ What is a **Large Language Model (LLM)?** 📚  
✅ How LLMs work and generate text ✍️  
✅ How to use **pre-trained LLMs** for text generation and question answering 🤖  
✅ Hands-on coding with **HPC for high-performance AI tasks** 🚀  
✅ Basics of **Hugging Face Transformers** for working with LLMs  

---

## 🔍 1. Accessing HPC & Setting Up Environment  

### 💻 Step 1: Access HPC Terminal via JupyterHub  
1️⃣ **Go to HPC**.  
2️⃣ **Click CI Logon** and log in using your school account.  
3️⃣ After logging in, open **your HPC Terminal** within JupyterLab.  

✅ You’re now ready to set up your LLM environment!  

---

## 🔧 2. Installing Dependencies & Setting Up Hugging Face  

### 💻 Step 2: Install Essential Libraries  
Open the **HPC Terminal** and run the following commands to install necessary Python libraries:  

```bash
pip install --user transformers torch pandas
```
▶ **Run the command** and wait for the installation to complete.  

✅ Now you have installed **Hugging Face Transformers, Torch, and Pandas** for working with LLMs!  

---

## 🤖 3. What is a Large Language Model (LLM)?  

### 🧠 Understanding LLMs in Simple Terms  
A **Large Language Model (LLM)** is an AI model that can understand and generate human-like text. It learns by analyzing huge amounts of text data, recognizing patterns, and predicting words based on context.  

### 📌 Real-World Examples:  
✅ **Chatbots** (Siri, Google Assistant, ChatGPT) 🗣️  
✅ **AI-powered writing assistants** (Grammarly, Jasper AI) ✍️  
✅ **Search engines** predicting your queries 🔍  
✅ **AI-generated stories, essays, and summaries** 📖  

---

## 🔥 4. How LLMs Work  

### 🛠️ How Do LLMs Generate Text?  

#### 📚 Training on Large Datasets  
LLMs are trained on **billions of words** from books, articles, and websites.  

#### 🔍 Predicting the Next Word  
When given a sentence, the model **predicts the most likely next word**.  

#### ✍️ Generating Coherent Responses  
By repeating this process, it **forms complete sentences that make sense**.  

📌 **Example: How AI predicts text**  
Input: `"The sky is"`  
Predicted Output: `"blue because of the way light scatters."`  

💡 *Think: Where else do you see AI predicting text? Jot down your ideas! 📝*  

---

## 🔧 5. Hands-on: Using a Pre-Trained LLM on HPC  

### 💻 Step 3: Open a Jupyter Notebook  
1️⃣ Navigate to **JupyterLab** on HPC.  
2️⃣ Inside the **Jupyter Notebook interface**, create a **new Python 3 (ipykernel) notebook**.  

---

### 📚 Step 4: Import Required Libraries  
Copy and paste the following code into a new **code cell** in Jupyter Notebook:  

```python
from transformers import pipeline  # Import pipeline from Hugging Face for easy LLM use
```
▶ **Run the code** (Click the play button ▶).  

---

### 🧠 Step 5: Load a Pre-Trained LLM  
💡 We will use **GPT-2**, a popular model that generates human-like text.  

Copy and paste the following code into a new **code cell**:  

```python
# Load a pre-trained model for text generation
generator = pipeline('text-generation', model='gpt2')
```
▶ **Run the code**.  

---

### 📝 Step 6: Generate Text Using the LLM  
Copy and paste the following code into a new **code cell**:  

```python
# Use the model to generate text based on a given prompt
output = generator("Once upon a time, in a faraway land, there was a magical forest.", max_length=100)
print(output[0]['generated_text'])
```
▶ **Run the code**.  

📌 **Expected Output:** The model will continue the sentence, creating a short **AI-generated story**! 📖  

🎯 **Exercise:** Try changing the prompt to something funny or mysterious! 🔥  

---

## 🤖 6. Using LLMs for Question Answering on HPC  

💡 LLMs can **answer questions based on a given context**!    

Copy and paste the following code into a new **code cell**:  

```python
# Load a pre-trained model for question answering
qa_pipeline = pipeline('question-answering', model='distilbert-base-uncased-distilled-squad')

# Example question and context
context = "Hugging Face is a company that provides tools and models for natural language processing. Their library, Transformers, is widely used in AI."
question = "What does Hugging Face do?"

# Use the model to answer the question based on the context
result = qa_pipeline(question=question, context=context)
print("Answer:", result['answer'])
```
▶ **Run the code**.  

📌 **Expected Output:** `"Hugging Face provides tools and models for natural language processing."`  

🎯 **Challenge:** Try asking the model a new question based on a different context!  

---

## 💾 7. Saving and Transferring Data on HPC  

### 📂 Step 7: Save the Generated Text  

```python
# Save generated text to a file
with open("generated_text.txt", "w") as f:
    f.write(output[0]['generated_text'])

print("Generated text saved successfully!")
```
▶ **Run the code** to save the generated text.  

---

### 📂 Step 8: Download the File to Your Local Machine  

1️⃣ **Go to JupyterLab** in your browser.  
2️⃣ **Find the file** `"generated_text.txt"` in the **working directory**.  
3️⃣ **Right-click the file and select Download**.  

✅ The generated text is now saved **locally on your computer**! 🎉  

---

## 🎯 8. Wrap-Up & Next Steps  

🎉 **Congratulations!** You learned how to:  

✅ Access **CSUSB HPC & JupyterLab** 🖥️  
✅ Use pre-trained **Large Language Models (LLMs)** 📚  
✅ Generate AI-powered text using **GPT-2** ✍️  
✅ Answer questions using **Hugging Face Transformers** 💬  
✅ Save and transfer your AI-generated text 🚀  

🚀 **Next Workshop:** Building an Advanced LLM Application on HPC! 🤖  

---

## 🔗 Additional AI & HPC Resources 📚  

📌 [**[CSUSB HPC Guide](https://hpc.csusb.edu/)**](https://hpc.csusb.edu) – Learn more about HPC & JupyterLab.  
📌 [**[Hugging Face Transformers Documentation](https://huggingface.co/docs)**](https://huggingface.co/docs) – Learn to use pre-trained LLMs.  
📌 [**[Google Colab Guide](https://colab.research.google.com/)**](https://colab.research.google.com/) – Cloud-based Jupyter Notebook for AI experiments.  
📌 [**[Deep Learning with Python – Francois Chollet](https://www.amazon.com/dp/1617294438)**](https://www.amazon.com/dp/1617294438) – A great book on deep learning fundamentals.  
📌 [**[Stanford CS224N: NLP with Deep Learning](http://web.stanford.edu/class/cs224n/)**](http://web.stanford.edu/class/cs224n/) – Stanford’s NLP course for understanding LLMs.  

🎉 **Keep exploring AI on HPC, and see you at the next workshop! 🚀** 