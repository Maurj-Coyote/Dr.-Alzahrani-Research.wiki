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
1️⃣ Open a web browser and go to [[CSUSB HPC Portal](https://hpc.csusb.edu/)](https://hpc.csusb.edu)  
2️⃣ Click **CI Logon** and use your school credentials to sign in  
3️⃣ Once logged in, find and **click on JupyterHub**
4️⃣ **Launch JupyterLab** by selecting the latest available version

✅ **Success!** You are now inside your HPC environment. 🎉

---

## 🔧 2. Setting Up Dependencies & Environment
### 📁 Step 2: Install Required Libraries
Now that you have your **HPC terminal** open, you need to install some essential libraries. Run the following command inside the **terminal**:
```bash
pip install --user transformers torch accelerate pandas kaggle
```
✅ **Success!** Libraries installed for running LLMs and working with datasets. 🎉

---

## 📊 3. Loading a Kaggle Dataset
### 💾 Step 3: Configure [Kaggle](https://www.kaggle.com/) API & Download Data
1️⃣ In your **HPC Terminal**, create a **Kaggle API key** if you haven't already:
   - Go to [Kaggle](https://www.kaggle.com/) and log in.
   - Click on your profile picture > **Account**.
   - Scroll down to **API** and click **Create New API Token**.
   - A `kaggle.json` file will be downloaded.

2️⃣ Move `kaggle.json` to the correct location:
```bash
mkdir -p ~/.kaggle
mv ~/Downloads/kaggle.json ~/.kaggle/
chmod 600 ~/.kaggle/kaggle.json
```

3️⃣ Download a dataset (for example, the **Google Playstore Apps dataset**):
```bash
kaggle datasets download -d gauthamp10/google-playstore-apps -p ~/playstore_data
unzip ~/playstore_data/google-playstore-apps.zip -d ~/playstore_data
```
✅ **Success!** Dataset downloaded and ready for analysis. 🎉

---

## 🤖 4. Running a Pre-Trained LLM on HPC
### 🏗️ Step 4: Load Dataset into Jupyter Notebook
1️⃣ In **JupyterLab**, open a **new notebook** (Python 3 Kernel).  
2️⃣ In the first code cell, run:
```python
import pandas as pd

# Load dataset
playstore_df = pd.read_csv("~/playstore_data/Google-Playstore.csv")

# Display the first few rows
playstore_df.head()
```
✅ **Success!** Dataset is now loaded into your notebook.

---

### ✍️ Step 5: Text Generation with GPT-2
Now, let’s generate some AI-based text:
```python
from transformers import pipeline

generator = pipeline('text-generation', model='gpt2')
output = generator("Once upon a time, in a futuristic city,", max_length=100)
print(output[0]['generated_text'])
```
📌 **Expected Output:** A short AI-generated futuristic story! 📖

💡 **Challenge:** Modify the prompt to experiment with different outputs.

---

### 🤔 Step 6: Analyze App Descriptions with GPT-2
Let’s generate additional insights from the dataset:
```python
sample_text = playstore_df['App'].sample(1).values[0] + " is an app that "
output = generator(sample_text, max_length=50)
print(output[0]['generated_text'])
```
📌 **Expected Output:** AI-generated completion for app descriptions!

💡 **Challenge:** Try generating product descriptions based on real app data.

---

## 🎯 5. Wrap-Up & Next Steps
🎉 Congratulations! You learned how to:
- ✅ Access **HPC & JupyterLab** 🖥️
- ✅ Install **LLM dependencies on HPC** 🔧
- ✅ Download and analyze **Kaggle datasets** 📊
- ✅ Use **GPT-2 for text generation** ✍️
- ✅ Apply AI to real-world app descriptions 🏗️

🚀 **Next Workshop:** Fine-tuning Custom LLMs on HPC!

---

## 🔗 Additional Resources 📚
- [[CSUSB HPC Documentation](https://hpc.csusb.edu/docs)](https://hpc.csusb.edu/docs) – How to use HPC for AI tasks.
- [[Hugging Face Transformers](https://huggingface.co/docs)](https://huggingface.co/docs) – Official guide for pre-trained AI models.
- [[Kaggle Datasets](https://www.kaggle.com/datasets)](https://www.kaggle.com/datasets) – Find real-world datasets for AI projects.
- [[Pandas Documentation](https://pandas.pydata.org/docs/)](https://pandas.pydata.org/docs/) – Learn how to handle structured data efficiently.

🎉 **Keep exploring AI, and see you at the next workshop!** 🚀