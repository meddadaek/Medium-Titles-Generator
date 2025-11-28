# 📌 Medium Titles Generator

AI-Powered Title Generator for Medium Articles

~# 🔥 Built by me — if you like it, please ⭐ star the repo!

This project is an AI-driven title generator designed to create clean, catchy, and SEO-optimized Medium-style titles.
It is powered by GPT-2 (or your custom fine-tuned version), trained on curated text data to produce high-quality titles from simple prompts.

# 🚀 Features

🎯 Generates Medium-quality article titles from short prompts

🧠 Uses GPT-2 or a fine-tuned variant

📓 Easy-to-understand Jupyter Notebook workflow

🔧 Fully customizable for any text-generation task

📦 Lightweight and easy to run on CPU or GPU

# 📁 Project Structure
├── medium_titles_generator.ipynb   # Main training & generation notebook
├── data/                           # Dataset folder 
└── README.md                       # Project documentation

# 🛠️ Installation & Setup
 Clone this repository
git clone https://github.com/meddadaek/Medium-Titles-Generator.git
cd <repo-name>


# 🧠 Train the Model

Open the notebook:

jupyter notebook medium_titles_generator.ipynb


Inside the notebook, you can:

Import the dataset

Tokenize the text

Configure the training pipeline

Train GPT-2

Save your custom model

The notebook is fully organized for easy experimentation.

# ✨ Generate Titles (Example Code)
from transformers import GPT2LMHeadModel, GPT2Tokenizer

model = GPT2LMHeadModel.from_pretrained("models/your_model")
tokenizer = GPT2Tokenizer.from_pretrained("models/your_model")

prompt = "The future of artificial intelligence"
inputs = tokenizer(prompt, return_tensors="pt")

output = model.generate(
    inputs["input_ids"],
    max_length=40,
    temperature=0.8,
    top_p=0.9,
    do_sample=True
)

print(tokenizer.decode(output[0], skip_special_tokens=True))

# 📌 Example Outputs

Some sample generated titles:

"The Future of AI: What’s Coming Next"

"How to Build Smarter Tools With Machine Learning"

"Why Creativity Still Matters in the Age of Automation"

# 🧩 Customization

You can easily adjust:

temperature → creativity

top_p → randomness

max_length → longer/shorter titles

Dataset → train for YouTube titles, blog titles, etc.

# ⭐ Support the Project

If this project helped you or inspired you,
please leave a star ⭐ on GitHub — it really supports my work!

# 📬 Contact

If you want improvements, new features, or help with training:
Just open an issue or DM me!
