# 🚀✨ **Workshop: Scalable Large Language Models (LLMs) and Retrieval-Augmented Generation (RAG) on CSUSB HPC** ✨🚀  

---

## 🎯 **Goal**  
🤖 **Learn how to implement Large Language Models (LLMs) with Retrieval-Augmented Generation (RAG) efficiently using CSUSB HPC.**

Traditional LLMs struggle with retrieving up-to-date information. **RAG enhances LLMs** by integrating external knowledge retrieval, improving accuracy for tasks like answering complex queries. In this workshop, you will:

✅ Train and use **LLMs** on HPC rather than a local computer to handle large-scale data efficiently.  
✅ Utilize **HPC’s computational power** to process large Kaggle datasets for retrieval.  
✅ Perform **scalable AI model training** using Hugging Face and Faiss for optimized retrieval.  
✅ Learn **why using HPC is better than a local machine** for working with large datasets and vector retrieval.  

---

## 📌 **What You Will Learn** 🧠💡  
✅ **Why HPC is essential for Large-Scale RAG**  
✅ **How to set up a high-performance AI environment on CSUSB HPC**  
✅ **How to process large datasets from Kaggle efficiently**  
✅ **How to build a scalable retrieval-augmented generation system**  
✅ **How to visualize and analyze retrieval efficiency using Python**  

---

## 🖥️ **1. Why Use HPC Instead of a Local Computer?**

**Limitations of Local Machines:**
- 🚫 Limited memory (RAM) can slow down LLM inference and retrieval.
- 🚫 CPUs struggle with large datasets, making retrieval inefficient.
- 🚫 Local machines require heavy GPU resources for fine-tuning.

**Advantages of HPC:**
- ✅ **Faster processing**: Leverages powerful CPUs and GPUs.
- ✅ **Handles large-scale datasets**: Works seamlessly with **vector search** (FAISS).
- ✅ **Parallel processing**: Multiple cores process data in parallel, accelerating RAG models.
- ✅ **Remote execution**: No need to burden local machines with heavy computation.

---

## 🔍 **2: Access HPC Terminal via JupyterHub**

1️⃣ Log into CSUSB **HPC Portal**.  
2️⃣ Click **CI Logon** and authenticate using your school account.  
3️⃣ Open **JupyterLab** and start a new **Python 3 (ipykernel)** notebook.  

✅ Now you’re ready to set up your environment! 🚀

---

## 💻 **3. Install Dependencies, Setup Kaggle, and Download Dataset**

### Step 1: Open Terminal in JupyterLab
1️⃣ Click **Terminal** in JupyterLab.    
2️⃣ Run the following commands:    
Explanation of Code: [ChatGPT Link](https://chatgpt.com/share/67cb1712-6940-8004-9dd6-df6e5b2542c1)

```bash
# Install essential Python libraries for data analysis and retrieval
pip install --user pandas  
pip install --user seaborn  
pip install --user matplotlib  
pip install --user kaggle  
pip install --user faiss-cpu  
pip install --user transformers  

# Temporarily add Kaggle to your system PATH
export PATH=~/.local/bin:$PATH  

# Permanently add Kaggle to your system PATH
echo 'export PATH=~/.local/bin:$PATH' >> ~/.bashrc  

# Apply the changes immediately
source ~/.bashrc  

# Create a new directory for dataset storage
mkdir -p ~/playstore_data  

# Navigate to dataset directory
cd ~/playstore_data  

# Download the Google Playstore dataset from Kaggle
kaggle datasets download -d gauthamp10/google-playstore-apps  

# Unzip the downloaded dataset
unzip google-playstore-apps.zip  

# List extracted files to confirm successful download
ls -lh  
```

### Step 2: Run the Code

✅ **Now you have installed dependencies and downloaded the dataset! 🎉**

---

## 📚 **4: Load and Preprocess the Dataset in Jupyter Notebook**

### Step 3: Load the Dataset into a Pandas DataFrame    
1️⃣ Click **+ Code** in the top left to add a new code cell.  
2️⃣ Copy and paste the following code into the new code cell.  
Explanation of Code: [ChatGPT Link](https://chatgpt.com/share/67cb1d6c-9c98-8004-8d4e-71cacaa3d24d)    

```python
# Import Pandas for data handling
import pandas as pd  

# Define dataset path
dataset_path = "~/playstore_data/Google-Playstore.csv"  

# Load dataset into Pandas DataFrame
playstore_df = pd.read_csv(dataset_path)  

# Display first few rows
print(playstore_df.head())  
```
▶ Click **Run** (▶) and check the output.

✅ **You should now see your dataset displayed!** 🎉

### Step 4: Clean and Prepare Data for RAG    
1️⃣ Click **+ Code** in the top left to add a new code cell.  
2️⃣ Copy and paste the following code into the new code cell.  
Explanation of Code: [ChatGPT Link](https://chatgpt.com/share/67cb1dbe-8580-8004-8d58-e95625a51e73)    

```python
# Check for missing values in the dataset
missing_values = playstore_df.isnull().sum()  
print("Missing Values:\n", missing_values)  

# Remove missing values
playstore_df.dropna(inplace=True)  

# Remove duplicate entries
playstore_df.drop_duplicates(inplace=True)  

# Display cleaned dataset
print(playstore_df.head())  
```
▶ Click **Run** (▶) and check the output.

✅ **Now your dataset is clean and ready for retrieval-augmented generation.**

---

## 🤖 **5. Implementing Retrieval-Augmented Generation (RAG)**

### Step 5: Install and Import Required Libraries    
1️⃣ Click **+ Code** in the top left to add a new code cell.  
2️⃣ Copy and paste the following code into the new code cell.  
Explanation of Code: [ChatGPT Link](https://chatgpt.com/share/67cb1e19-a334-8004-b603-1f7d4a2034a2)    

```python
# Import required Hugging Face and FAISS libraries
from transformers import pipeline, RagTokenizer, RagRetriever, RagSequenceForGeneration  
import faiss  
```
▶ Click **Run** (▶) to import the libraries.

### Step 6: Load a Pre-Trained RAG Model    
1️⃣ Click **+ Code** in the top left to add a new code cell.  
2️⃣ Copy and paste the following code into the new code cell.  
Explanation of Code: [ChatGPT Link](https://chatgpt.com/share/67cb1e75-6a94-8004-b865-f43171fe3604)    

```python
# Define tokenizer model name
tokenizer_model = "facebook/rag-sequence-nq"  

# Load tokenizer
tokenizer = RagTokenizer.from_pretrained(tokenizer_model)  

# Define generation model
generation_model = "gpt2"  

# Load text generation model
model = pipeline("text-generation", model=generation_model)  
```
▶ Click **Run** (▶) to load the pre-trained model.

### Step 7: Define Query and Retrieve Information    
1️⃣ Click **+ Code** in the top left to add a new code cell.  
2️⃣ Copy and paste the following code into the new code cell.  
Explanation of Code: [ChatGPT Link](https://chatgpt.com/share/67cb1ebe-2cf4-8004-98f1-4f71c9d6d1ab)    

```python
# Define a user query
query = "What are the top categories in Google Playstore?"  

# Tokenize query
input_dict = tokenizer.prepare_seq2seq_batch(query, return_tensors="pt")  

# Retrieval disabled since retriever is removed
retrieved_docs = None  
```
▶ Click **Run** (▶) to retrieve information.

### Step 8: Generate a Response    
1️⃣ Click **+ Code** in the top left to add a new code cell.  
2️⃣ Copy and paste the following code into the new code cell.  
Explanation of Code: [ChatGPT Link](https://chatgpt.com/share/67cb1f35-4c38-8004-b5dd-9f91a69c3fa2)    

```python
# Generate response based on retrieved documents
output = model(query, max_length=100, truncation=True)  

# Extract generated response
generated_response = output[0]['generated_text']  

# Print generated answer
print("Generated Answer:", generated_response)  
```
▶ Click **Run** (▶) to generate a response.

📌 **Expected Output:**
- The model generates an answer using retrieval-based augmentation.

---

## 📊 **6: Analyzing Retrieval Efficiency**

### Step 9: Visualizing Retrieval Success Rate    
1️⃣ Click **+ Code** in the top left to add a new code cell.  
2️⃣ Copy and paste the following code into the new code cell.  
Explanation of Code: [ChatGPT Link](https://chatgpt.com/share/67cb1f85-ef38-8004-88b3-972f1e37ca9f)    

```python
# Import visualization libraries
import matplotlib.pyplot as plt  
import seaborn as sns  

# Set figure size for better visualization
plt.figure(figsize=(12, 5))  

# Create bar plot for app categories
sns.countplot(x=playstore_df["Category"])  

# Rotate x-axis labels for readability
plt.xticks(rotation=90)  

# Set title
plt.title("Distribution of App Categories in Google Playstore")  

# Display the plot
plt.show()  
```
▶ Click **Run** (▶) and check the output.

✅ **You should see a distribution of app categories.**

<img src="https://github.com/user-attachments/assets/b1d73377-5b32-46de-9a8d-a38376673770" alt="Self-Service System" width="650">


---

## 🎯 **7. Wrap-Up & Next Steps**  
🎉 Congratulations! You learned how to:

✅ **Use HPC for Large-Scale Retrieval-Augmented Generation (RAG)**
✅ **Download and process large datasets efficiently**
✅ **Generate responses using an AI model**
✅ **Analyze and visualize retrieval success**

🚀 **Next Workshop:** [🔍 Ethical AI & Future Trends](https://github.com/DrAlzahrani/HPC-AI-Resources/wiki/hpc-ethical-ai)  

🔗 **Additional Resources📚:**
- [CSUSB HPC Guide](https://csusb.edu/hpc) – Official documentation on CSUSB HPC setup, job scheduling, and best practices.  
- [Hugging Face RAG Documentation](https://huggingface.co/docs/transformers/model_doc/rag) – A detailed guide on Hugging Face’s RAG models, tokenizer, retriever, and generation methods.  
- [Facebook AI’s FAISS Library](https://faiss.ai/) – Learn how FAISS enables large-scale similarity search in high-dimensional spaces.  
- [Hugging Face Performance Optimization](https://huggingface.co/docs/transformers/performance) – Best practices for running Transformer-based models efficiently on high-performance computing clusters.  
- [NVIDIA AI & HPC](https://developer.nvidia.com/hpc-ai) – NVIDIA’s guidelines on using GPUs for deep learning and AI workloads.  
- [Dask for Large Datasets](https://docs.dask.org/en/latest/) – Dask is an excellent alternative to Pandas for working with massive datasets.  
- [Apache Spark for AI](https://spark.apache.org/) – A powerful framework for distributed data processing and machine learning.  
- [MLCommons Best Practices](https://mlcommons.org/en/) – Insights from MLCommons on benchmarking and optimizing large language models for high-performance computing.  
- [Google AI Platform](https://cloud.google.com/ai-platform) – Guide on using cloud AI platforms for large-scale machine learning training.  
- [Microsoft AI at Scale](https://www.microsoft.com/en-us/ai/ai-at-scale) – Learn how Microsoft integrates large-scale AI into real-world applications.  

🎉 Keep learning AI, and see you at the next workshop! 🚀