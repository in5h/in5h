
---

# 🎬 Filmception – Movie Genre Predictor

**Filmception** is a Python-based desktop app that predicts movie genres from plot summaries using machine learning. It also translates summaries into Urdu, Arabic, and Korean, and generates audio using text-to-speech. Built with `Tkinter`, it features a modern GUI and tools for genre prediction, similarity matching, and model evaluation.

---

## ✨ Features

* 🎯 Genre prediction with Random Forest (multi-label classification)
* 🔍 Similarity search using TF-IDF & Cosine Similarity
* 🌐 Summary translation (Urdu, Arabic, Korean)
* 🔊 Audio generation via gTTS
* 📊 Confusion matrix visualization

---

## ⚙️ Requirements

```bash
pip install pandas numpy scikit-learn googletrans==4.0.0-rc1 gTTS matplotlib seaborn
```

---

## 🚀 Run the App

1. Place `plot_summaries.txt` and `movie.metadata.tsv` in the same folder.
2. Run:

```bash
python main.py
```

---

## 📁 Project Files

* `main.py` – Main application
* `plot_summaries.txt` – Movie summaries
* `movie.metadata.tsv` – Genre metadata
* `audio_outputs/` – Generated speech files

---

## 📄 License

Open-source under the [MIT License](LICENSE).

---

👩‍💻 Author
Insharah Aman
🎓 Cybersecurity Student | 🎨 Artist | 💻 Developer
🔗 https://www.linkedin.com/in/insharah-aman/ 
