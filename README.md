Twitter Sentiment Classifier

Hello,

This repository contains my Machine Learning project for a Twitter Sentiment Classifier. The goal of this project is to practice and explore basic Natural Language Processing (NLP) concepts by analyzing Twitter data and classifying tweets based on sentiment.

The project was developed using Google Colab. Below are the steps required to run the notebook successfully.

Getting Started

When using Google Colab, you will typically have a default folder in your Google Drive called “Colab Notebooks.” Place the project notebook inside this folder.

Within the same directory, you will need to create an additional folder structure for the dataset and saved models.

Required Folder Structure

Inside Colab Notebooks, create the following folder:

sentiment_data_twitter

Within this folder, create another folder called:

pickleModels

This folder will be used to store the trained pickle models generated during the execution of the notebook.

Your final folder structure should look like this:

Colab Notebooks/
│
├── Twitter_Sentiment_Classifier.ipynb
│
└── sentiment_data_twitter/
    └── pickleModels/

Once this structure is created, you can run the notebook and it will be able to access the dataset and store the trained models correctly.

Dataset

The dataset used for this project was obtained from Kaggle:
https://www.kaggle.com/datasets/kazanova/sentiment140

For convenience, I renamed the dataset file to kaggledatatwitter.csv, as the original file name was quite long.

Model

After preprocessing and vectorizing the tweet data using TF-IDF, it became possible to apply relatively simple machine learning models such as Logistic Regression and Support Vector Machines (SVM) to perform sentiment classification. Despite their simplicity, these models are surprisingly effective for this type of text classification task.

Notes

This project was primarily created for learning and practice purposes, so the overall structure is intentionally simple.

If you have any questions or suggestions, feel free to reach out at: chyshoimys@gmail.com.
