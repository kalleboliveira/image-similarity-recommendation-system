# 🖼️ Sistema de Recomendação por Similaridade Visual de Imagens

![Python](https://img.shields.io/badge/Python-3.9+-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange)
![Keras](https://img.shields.io/badge/Keras-Deep%20Learning-red)
![Status](https://img.shields.io/badge/Status-Concluído-success)
![Colab](https://img.shields.io/badge/Google%20Colab-Ready-yellow)

## 📌 Descrição do Projeto

Este projeto implementa um **Sistema de Recomendação por Imagens**, capaz de sugerir produtos visualmente similares a partir de uma imagem de entrada.  
Diferente de sistemas tradicionais, **não são utilizados dados textuais**, como preço, marca ou descrição, apenas a **aparência visual** (cor, formato, textura e estilo).

A recomendação é feita através da extração de características visuais utilizando **Deep Learning com Transfer Learning**.

---

## 🎯 Objetivo

- Classificar e recomendar imagens com base em similaridade visual  
- Utilizar redes neurais convolucionais pré-treinadas  
- Aplicar métricas de similaridade entre vetores de características  

---

## 🧠 Abordagem Utilizada

- **Transfer Learning**
- **CNN pré-treinada (MobileNetV2)**
- Extração de **embeddings visuais**
- **Cosine Similarity** para cálculo de similaridade
- Retorno das **Top-N imagens mais similares**

---

## 🗂️ Estrutura do Projeto

├── dataset/
│ ├── watch/
│ ├── shoes/
│ ├── tshirt/
│
├── notebook.ipynb
├── README.md


---

## 🛠️ Tecnologias Utilizadas

- Python  
- TensorFlow / Keras  
- MobileNetV2  
- NumPy  
- Scikit-learn  
- Matplotlib  
- Google Colab  

---

## 🚀 Execução

O projeto foi desenvolvido para ser executado no **Google Colab**, sem necessidade de configuração local.

📎 Notebook disponível no repositório.

---

## 📊 Resultado Esperado

Dada uma imagem de entrada, o sistema retorna uma lista de produtos **visualmente semelhantes**, priorizando aparência, estilo e formato.

---

## 📚 Referências

- https://keras.io/api/applications/
- https://scikit-learn.org/stable/modules/metrics.html
- https://colab.research.google.com/

---

## 👨‍💻 Autor

Projeto desenvolvido como parte dos desafios práticos da **DIO – Digital Innovation One**.
