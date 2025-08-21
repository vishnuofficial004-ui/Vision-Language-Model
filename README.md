# Vision-Language-Model
Developed a Vision Language Model using Open AI's CLIP and retrieved images using text and related images.


# Image Retrieval with CLIP + FAISS  

This project implements an image retrieval system using **OpenAI’s CLIP model** and **FAISS** for efficient similarity search.  
It supports both **text-to-image search** (retrieving images relevant to a text query) and **image-to-image search** (finding visually similar images).  

---

## Features
-  Search images using natural language queries  
-  Search visually similar images using another image  
-  Evaluate retrieval with **Precision@K**  
-  Fast similarity search using FAISS indexing  

---

##  Dataset
This example uses the [Flickr30k dataset](http://shannon.cs.illinois.edu/DenotationGraph/).  
You can replace it with any dataset of images and captions.  

> ⚠Note: The dataset itself is **not included** in this repository.  

---

## ⚙️ Installation
1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/Image-Retrieval-CLIP-FAISS.git
   cd Image-Retrieval-CLIP-FAISS
