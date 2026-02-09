# 🖼️ Image Classification

## 📌 Overview
Proyek **Image Classification** ini bertujuan membangun model klasifikasi gambar menggunakan teknik *machine learning* / *deep learning*. Model hasil pelatihan dapat digunakan untuk mengenali dan mengklasifikasikan gambar ke dalam kategori yang telah dilatih.

## 🧠 Features
- Dataset gambar yang sudah diproses untuk input model
- Model disimpan dalam beberapa format:  
  • TensorFlow SavedModel  
  • TensorFlow.js  
  • TensorFlow Lite  
- Notebook eksplorasi (`notebookpt2.ipynb`) untuk eksperimen dan pelatihan model  
- `requirements.txt` berisi daftar dependensi Python

## 🛠️ How it Works
1. **Preprocessing**  
   Dataset gambar dibersihkan, dinormalisasi dan siap digunakan untuk pelatihan model.

2. **Training**  
   Arsitektur model CNN (Convolutional Neural Network) dibuat dan dilatih pada dataset.

3. **Export Model**  
   Model diekspor ke beberapa format agar dapat digunakan di berbagai platform:  
   • TensorFlow SavedModel  
   • TensorFlow.js (web deployment)  
   • TFLite (mobile/embedded)


## 🚀 Usage
1. Clone repository:  
   `git clone https://github.com/farisgp/image-classification.git`

2. Install dependencies:  
   `pip install -r requirements.txt`

3. Buka Jupyter Notebook dan jalankan `notebookpt2.ipynb` untuk melihat pipeline data dan eksperimen model.

## 🧪 Evaluation
Eksperimen model dapat dilihat langsung dari file notebook mengenai akurasi, *loss curve*, dan visualisasi prediksi.


