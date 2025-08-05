# PROJECT_NAME : Book Recommender System (SVD-based)
*COMPANY* : CODETECH IT SOLUTIONS  
*NAME* : MAYANK PRATAP SINGH  
*INTERN_ID* : CT04DH1775  
*DOMAIN* : MACHINE LEARNING  
*DURATION* : 4 WEEKS  
*MENTOR* :  Neela Santhosh Kumar  



## 📖 Project Overview
This project is a **Book Recommendation System** built using **Collaborative Filtering** and **Matrix Factorization (SVD)** techniques.

- Uses the **Goodbooks-10k dataset** containing:
  - 53,424 users  
  - 10,000 books  
  - 1 million ratings
- Provides **personalized recommendations** to users based on their reading preferences.
- Includes **evaluation metrics and visualizations** for better insights.


## 🚀 Key Features-

- **Data Preprocessing:** Creation of a User-Item matrix

- **Matrix Factorization with SVD:** Dimensionality reduction to extract latent factors

- **Top-N Recommendations:** Suggests books users are most likely to enjoy

- **Evaluation:** Memory-safe RMSE calculation for model performance

- **Visualizations:**-

  - Ratings sparsity heatmap
  



## 📂 Project Structure-

Book-Recommender-System/

│
├── data/

│ ├── books.csv # Books metadata

│ ├── ratings.csv # User-Book ratings

│
├── notebooks/

│ └── Book_Recommender.ipynb # Main Colab notebook

│
├── outputs/

│ ├── book_recommendations.csv # Top-5 recommendations for users

│ ├── heatmap.png # Ratings sparsity visualization

│ 
├── README.md # Project documentation

└── requirements.txt # Dependencies


---

## ⚙️ Installation & Setup

 **Clone this repository**-


git clone https://github.com/yourusername/Book-Recommender-System.git
cd Book-Recommender-System

Install dependencies-

pip install -r requirements.txt

Run the notebook

Open Book_Recommender.ipynb in Jupyter Notebook or Google Colab

Follow the step-by-step workflow-


📊 Workflow

Load and explore dataset

Prepare User-Item matrix

Apply SVD for matrix factorization

Predict ratings & generate Top-N recommendations

Evaluate using Memory-Safe RMSE

Visualize ratings sparsity & user clusters

🎨 Visualizations-

1️⃣ Ratings Matrix Sparsity (Heatmap)

📈 Example Recommendations-

user_id	  book_id	title	 predicted_rating

10	 258	 The Hobbit	 4.89
10	 4081	 Harry Potter   	4.

🏆 Learning Outcomes-

During this project, I learned:

Handling large-scale sparse datasets in machine learning

Implementing collaborative filtering using SVD

Memory optimization techniques to prevent Colab crashes

Creating professional project structures for GitHub

Evaluating recommendation systems with RMSE

📧 Contact
Mayank Pratap Singh

Email: mayankpratapsingh761@gmail.com

LinkedIn: www.linkedin.com/in/mayank-pratap-singh-14a82121a

GitHub: Mayanks00




