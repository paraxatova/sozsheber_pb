# SózSheber — Qaraqalpaq tili imla qátelerin anıqlaw hám dúzetiw sisteması

**SózSheber** — bul Qaraqalpaq tilindegi tekstlerde ushırasatuǵın orfografiyalıq hám imla qátelerin avtomatikalıq túrde anıqlaw hám dúzetiwge arnalǵan neyron torı modeli hám veb-qosımsha.

---

## 📋 Proekt haqqında

Qaraqalpaq tilindegi tekstlerdi qayta islew (NLP) baǵdarında jaratılǵan bul sistema eki tiykarǵı bólimnen turadı:
1. **Deep Learning Modeli (Seq2Seq BiLSTM):** Hárip dárejesinde (character-level) isleytuǵın **Bidirectional LSTM Encoder-Decoder** neyron torı. Ol qaraqalpaq tiline tán háriplerdiń (`á, ó, ú, ǵ, ń, ı, q, h`) almasıp ketiwi, túsip qalıwı yamasa qosılıp qalıwı sıyaqlı qátelerdi kontekst tiykarında dúzetedi.
2. **Veb-qosımsha hám REST API:** Python (Flask) hám PostgreSQL (Supabase) tiykarında islengen, sózler bazasın basqarıw admin-paneli hám tekstti tekseriw interfeysine iye veb-xızmet.

---

## 📊 Dataset

Modeldi oqıtıw ushın HuggingFace platformasındaǵı ashıq korpus qollanıldı:
* **Dataset:** [`bekan/karakalpak_corpus_v2_m`](https://huggingface.co/datasets/bekan/karakalpak_corpus_v2_m)
* **Maǵlıwmatlardı tayarlaw (Preprocessing):** Korpusdaǵı sapalı gáplerden avtomatikalıq túrde jasalma imla qáteleri (hárip almasıwı, túsip qalıwı, orın almasıwı) payda etilip, oqıtıw (85%) hám validatsiya (15%) toplamlarına ajıratıldı.

---

## 🧠 Model arxitekturası hám nátiyjeler

* **Arxitektura:** Character-level Seq2Seq (`Embedding` → `Bidirectional LSTM` Encoder → `LSTM` Decoder → `Dense Softmax`)
* **Optimizator:** Adam (`sparse_categorical_crossentropy` loss)
* **Oqıtıw ortalıǵı:** Google Colab (Tesla T4 GPU)
* **Erisilgen anıqlıq (Accuracy):**
  * **Training Accuracy:** ~97.8%
  * **Validation Accuracy:** ~96.9%

---

## 🛠️ Qollanılǵan texnologiyalar

* **Machine Learning / NLP:** Python, TensorFlow / Keras, NumPy, HuggingFace `datasets`, Matplotlib
* **Backend & Database:** Flask, Supabase (PostgreSQL), `difflib`
* **Frontend:** HTML5, CSS3, Tailwind CSS, JavaScript
* **Deployment:** Docker, Render, Google Cloud Run

---

## 🚀 Iske túsiriw tártibi

### 1. Neyron torı modelin oqıtıw (Google Colab)
1. `karakalpak_spell_checker.ipynb` faylın Google Colab'ta ashıń.
2. **Runtime → Change runtime type → T4 GPU** tańlań.
3. Barlıq yacheykalardı izbe-iz iske túsiriń (`Ctrl + F9`). Juwmaǵında `karakalpak_spell_corrector.keras` modeli hám anıqlıq/xatolik grafikleri payda boladı.

### 2. Veb-qosımshanı lokal kompyuterde iske túsiriw
```bash
# Repositoriydi júklep alıw
git clone [https://github.com/paraxatova/sozsheber_bp.git](https://github.com/paraxatova/sozsheber_bp.git)
cd sozsheber_bp

# Kerekli kitapxanalardı ornatıw
pip install -r requirements.txt

# Serverdi iske túsiriw
python app.py
