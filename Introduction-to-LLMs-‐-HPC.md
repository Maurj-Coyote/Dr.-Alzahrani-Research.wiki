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
✅ Running **batch jobs** for LLM processing on **HPC clusters** ⚡  

---

## 🏆 Why Use HPC for Large Language Models?
### 🚀 The Power of High-Performance Computing (HPC)
LLMs are computationally expensive! Running them on personal devices can be **slow**, **memory-intensive**, and sometimes **impossible**. HPC systems solve this by:
- **Parallelizing workloads** for faster execution ⚡
- **Providing GPU acceleration** to handle large-scale deep learning models 🎮
- **Handling large datasets** efficiently 📊
- **Allowing batch processing** for automating multiple AI tasks 🏗️

💡 *Think: What AI tasks can benefit from HPC? Jot down your ideas! 📝*

---

## 🔥 1. Getting Started: Accessing HPC via JupyterLab
### 🖥️ Step 1: Log in to CSUSB HPC
1️⃣ Open a web browser and go to [[CSUSB HPC Portal](https://hpc.csusb.edu/)](https://hpc.csusb.edu)  
2️⃣ Click **CI Logon** and use your school credentials to sign in  
3️⃣ Once logged in, find and **click on JupyterHub**
4️⃣ **Launch JupyterLab** by selecting the latest available version

✅ **Success!** You are now inside your HPC environment. 🎉

### 💻 Step 2: Open a Terminal in JupyterLab
To run commands, you need a **Terminal**:
1️⃣ In **JupyterLab**, look at the left-hand sidebar. Click on the **Launcher (a + icon)** if it’s not already open.  
2️⃣ Scroll down until you see the **Terminal** icon under “Other.” Click on it to open a new terminal window.  
3️⃣ A new terminal will appear, ready for you to enter commands.  

✅ **Success!** Your HPC terminal is open and ready for commands.

---

## 🔧 2. Setting Up Dependencies & Environment
### 📁 Step 3: Install Required Libraries
Now that you have your **HPC terminal** open, you need to install some essential libraries. Run the following command inside the **terminal**:
```bash
pip install --user transformers torch accelerate
```
✅ **Success!** Libraries installed for running LLMs. 🎉

### ⚡ Step 4: Allocate Resources for LLMs
Since LLMs require significant resources, you need to request a **GPU** for faster inference. In the **terminal**, run:
```bash
salloc --partition=gpu --gres=gpu:1 --time=2:00:00
```
💡 This command allocates **1 GPU** for 2 hours. If you need more time or a different partition, adjust accordingly.

✅ **Success!** You now have a GPU allocated for your HPC session.

---

## 🏗️ 3. Running a Pre-Trained LLM on HPC
### 🤖 Step 5: Import Libraries in a Jupyter Notebook
1️⃣ In **JupyterLab**, click on **Launcher (a + icon)** in the left sidebar.  
2️⃣ Under **Notebook**, select **Python 3 (ipykernel)** to create a new notebook.  
3️⃣ In the first cell, paste the following code and run it:
```python
from transformers import pipeline
```
✅ **Success!** Hugging Face Transformers is now available. 🎉

### 📝 Step 6: Load a Pre-Trained Model
In the next **code cell**, paste and run:
```python
generator = pipeline('text-generation', model='gpt2')
```

✅ **Success!** Model is now ready for inference.

### ✍️ Step 7: Generate Text Using GPT-2
In another new **code cell**, paste and run:
```python
output = generator("Once upon a time, in a futuristic city,", max_length=100)
print(output[0]['generated_text'])
```
📌 **Expected Output:** A short AI-generated futuristic story! 📖

💡 **Challenge:** Try modifying the prompt to see different outputs.

---

## 🧠 4. Question Answering with LLMs on HPC
### 📚 Step 8: Load a Pre-Trained QA Model
In a new **code cell**, paste and run:
```python
qa_pipeline = pipeline('question-answering', model='deepset/roberta-base-squad2')
```
✅ **Success!** We loaded a **RoBERTa-based QA model**.

### 💡 Step 9: Ask a Question
Now, test the model with a sample passage:
```python
context = "HPC enables researchers to solve complex problems by utilizing parallel computing and high-speed data processing."
question = "What does HPC help researchers do?"

result = qa_pipeline(question=question, context=context)
print("Answer:", result['answer'])
```
📌 **Expected Output:** "solve complex problems"

💡 **Challenge:** Modify the context and question to explore more answers!

---

## ⚡ 5. Running LLMs on HPC as Batch Jobs
If you need to **process multiple text prompts or questions**, submit a **batch job** instead of running each task manually.

### 🏗️ Step 10: Create a Batch Script
Go back to the **HPC Terminal** and create a script:
```bash
touch llm_batch.sh
nano llm_batch.sh
```
Paste this inside:
```bash
#!/bin/bash
#SBATCH --job-name=llm_job
#SBATCH --output=llm_output.txt
#SBATCH --partition=gpu
#SBATCH --gres=gpu:1
#SBATCH --time=2:00:00

module load python/3.8
pip install --user transformers torch accelerate

python -c "
from transformers import pipeline;
generator = pipeline('text-generation', model='gpt2');
print(generator('AI is changing the world by', max_length=100))
"
```
Save and exit (CTRL+X, then Y, then ENTER).

### 🚀 Step 11: Submit the Job
Run the script with:
```bash
sbatch llm_batch.sh
```
✅ **Success!** Your LLM job will now run in the background on HPC.

To check the status:
```bash
squeue -u $USER
```
To see results:
```bash
cat llm_output.txt
```

---

## 🎯 6. Wrap-Up & Next Steps
🎉 Congratulations! You learned how to:
- ✅ Access **HPC & JupyterLab** 🖥️
- ✅ Install **LLM dependencies on HPC** 🔧
- ✅ Use **GPT-2 for text generation** ✍️
- ✅ Use **RoBERTa for question-answering** 💡
- ✅ Run **batch jobs for efficient LLM execution** ⚡

🚀 **Next Workshop:** Training Custom LLMs on HPC!

---

## 🔗 Additional Resources 📚
- [CSUSB HPC Documentation](https://hpc.csusb.edu/docs) – How to use HPC for AI tasks.
- [Hugging Face Transformers](https://huggingface.co/docs) – Official guide for pre-trained AI models.
- [Python for HPC](https://docs.python.org/3/library/multiprocessing.html) – Learn parallel processing in Python.
- [HPC Batch Jobs](https://slurm.schedmd.com/documentation.html) – Guide to SLURM for job scheduling.

🎉 **Keep exploring AI, and see you at the next workshop!** 🚀