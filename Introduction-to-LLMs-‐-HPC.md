# 🚀✨ Workshop: Running Large Language Models (LLMs) on HPC ✨🚀

## 🎯 Goal
🤖 Learn how to efficiently run Large Language Models (LLMs) on **High-Performance Computing (HPC) systems**, leveraging **JupyterLab** for scalable text generation and question-answering tasks. Whether you're new to LLMs or HPC, this hands-on workshop will guide you through the essentials! 🚀

---

## 📌 What You Will Learn 🧠💡
✅ Why use **HPC** for running LLMs? 🚀  
✅ How to access and navigate **CSUSB HPC & JupyterLab** 🖥️  
✅ Basics of **LLMs** and how they generate text ✍️  
✅ How to run **pre-trained LLMs on HPC** for faster processing ⏩  
✅ Using **Hugging Face Transformers** for text generation and QA  
✅ Working with a **Kaggle dataset** for real-world applications 📊  

---

## 🏆 Why Use HPC for Large Language Models?
### 🚀 The Power of High-Performance Computing (HPC)
LLMs are computationally expensive! Running them on personal devices can be **slow**, **memory-intensive**, and sometimes **impossible**. HPC systems solve this by:
- **Parallelizing workloads** for faster execution ⚡
- **Providing GPU acceleration** to handle large-scale deep learning models 🎮
- **Handling large datasets** efficiently 📊

💡 *Think: What AI tasks can benefit from HPC? Jot down your ideas! 📝*

---

## 🔥 1. Getting Started: Accessing HPC via JupyterLab
### 🖥️ Step 1: Log in to CSUSB HPC
1️⃣ Open a web browser and go to [CSUSB HPC Portal](https://hpc.csusb.edu/)  
2️⃣ Click **CI Logon** and use your school credentials to sign in  
3️⃣ Once logged in, find and **click on JupyterHub**
4️⃣ **Launch JupyterLab** by selecting the latest available version

✅ **Success!** You are now inside your HPC environment. 🎉

---

## 🔧 2. Setting Up Dependencies & Environment
### 📁 Step 2: Install Required Libraries
Now that you have your **HPC terminal** open, install essential libraries and configure Kaggle:    
Explanation of Code: [ChatGPT Link](https://chatgpt.com/share/67cb1712-6940-8004-9dd6-df6e5b2542c1)
```bash
# Install essential Python libraries for data analysis and visualization
pip install --user pandas seaborn matplotlib kaggle  

# Temporarily add Kaggle to your system PATH
export PATH=~/.local/bin:$PATH  

# Permanently add Kaggle to your system PATH
echo 'export PATH=~/.local/bin:$PATH' >> ~/.bashrc  

# Apply the changes immediately
source ~/.bashrc  

# Create a new directory for your dataset and navigate into it
mkdir -p ~/playstore_data && cd ~/playstore_data  

# Download the Google Playstore dataset from Kaggle
kaggle datasets download -d gauthamp10/google-playstore-apps  

# Unzip the downloaded dataset
unzip google-playstore-apps.zip  

# List the extracted files to confirm successful download
ls -lh  
```

▶ Run the code    
✅ **Success!** Dataset downloaded and ready for analysis. 🎉

---

## 🤖 3. Running a Pre-Trained LLM on HPC
### 🏗️ Step 3: Load Dataset into Jupyter Notebook
1️⃣ In **JupyterLab**, open a **new notebook** (Python 3 Kernel).  
2️⃣ In the first code cell, run:    
Explanation of Code: [ChatGPT Link](https://chatgpt.com/share/67cb1794-47c4-8004-86e4-4231aa963ed4)
```python
import pandas as pd

# Load dataset into a Pandas DataFrame
playstore_df = pd.read_csv("~/playstore_data/Google-Playstore.csv")

# Display the first few rows to understand its structure
print("Dataset Preview:")
print(playstore_df.head())

# Show column names for reference
print("\nColumn Names:", playstore_df.columns.tolist())
```
▶ Run the code    
✅ **Success!** Dataset is now loaded into your notebook and ready for analysis.

---

### ✍️ Step 4: Text Generation with GPT-2
This step demonstrates how an LLM can generate text based on a given prompt.

Explanation of Code: [ChatGPT Link](https://chatgpt.com/share/67cb17fa-9d94-8004-82cf-28100b37fbdb)

1️⃣ In a new code cell, import the necessary library:
```python
from transformers import pipeline
```
2️⃣ Load the GPT-2 model, which is a pre-trained language model:
```python
generator = pipeline('text-generation', model='gpt2')
```
3️⃣ Generate text based on a given prompt:
```python
prompt = "Once upon a time, in a futuristic city,"
output = generator(prompt, max_new_tokens=50)
print("Generated Story:")
print(output[0]['generated_text'])
```
▶ Run the code    
📌 **Expected Output:** A short AI-generated futuristic story! 📖

💡 **Challenge:** Modify the `prompt` variable to explore different stories.

---

### 🤔 Step 5: Analyze App Descriptions with GPT-2
Instead of manually writing descriptions, let’s use GPT-2 to generate app descriptions automatically.

Explanation of Code: [ChatGPT Link](https://chatgpt.com/share/67cb1863-4454-8004-844c-41cb9b1f197e)

1️⃣ Extract app names and format them into prompts:
```python
# Ensure app names are valid strings and remove missing values
app_descriptions = [f"{str(app)} is an app that " for app in playstore_df['App Name'].dropna()]
```
2️⃣ Use GPT-2 to generate descriptions for each app:
```python
outputs = generator(app_descriptions[:10], max_new_tokens=50)  # Limiting to 10 for faster processing
```
3️⃣ Print generated app descriptions:
```python
print("Generated App Descriptions:")
for app, output in zip(playstore_df['App Name'][:10], outputs):
    print(f"{app}: {output[0]['generated_text']}")
```
▶ Run the code    
📌 **Expected Output:** AI-generated app descriptions for multiple apps.

💡 **Challenge:** Try processing more than 10 apps to analyze the variety of AI-generated text.

---

## 🎯 4. Wrap-Up & Next Steps
🎉 Congratulations! You learned how to:
- ✅ Access **HPC & JupyterLab** 🖥️
- ✅ Install **LLM dependencies on HPC** 🔧
- ✅ Download and analyze **Kaggle datasets** 📊
- ✅ Use **GPT-2 for text generation** ✍️
- ✅ Apply AI to real-world app descriptions 🏗️

🚀 **Next Workshop:** [📚 LLM + RAG (AI-Powered Search)](https://github.com/DrAlzahrani/HPC-AI-Resources/wiki/hpc-llm-rag)

---

## 🔗 Additional Resources 📚
- [CSUSB HPC Documentation](https://hpc.csusb.edu/docs) – How to use HPC for AI tasks.
- [Hugging Face Transformers](https://huggingface.co/docs) – Official guide for pre-trained AI models.
- [Kaggle Datasets](https://www.kaggle.com/datasets) – Find real-world datasets for AI projects.
- [Pandas Documentation](https://pandas.pydata.org/docs/) – Learn how to handle structured data efficiently.
- [Microsoft Learn: Introduction to Machine Learning](https://learn.microsoft.com/en-us/training/modules/intro-to-machine-learning/) – A beginner-friendly introduction to machine learning concepts.
- [Google Colab Guide](https://colab.research.google.com/) – A free cloud-based Jupyter Notebook for running AI experiments.
- [Fast.ai’s Practical Deep Learning for Coders](https://course.fast.ai/) – A beginner-friendly course on deep learning.

🎉 **Keep exploring AI, and see you at the next workshop!** 🚀