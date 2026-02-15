# 📊 A/B Campaign Analytics Dashboard (Streamlit)

A web app built with **Streamlit** to simulate, analyze, and visualize the performance of A/B push notification campaigns. The dashboard generates random campaign performance data, compares two variants, determines a winner based on click-through rate, and simulates rollout to the rest of the user base.

---

## 🚀 Features

✔ Simulate A/B campaigns with adjustable parameters
✔ Compare delivery, display & click metrics for two campaign variants
✔ Identify the winning campaign based on **Click-Through Rate (CTR)**
✔ Visualize results with funnel charts using **Plotly**
✔ Generate a final performance summary of the full rollout

---

## 📌 Screenshot

<img width="2553" height="1395" alt="image" src="https://github.com/user-attachments/assets/db763f2c-7d07-4688-b556-48d3183b07ae" />

---

## 🖥️Live Demo
https://yash-kantharia-ab-analytics.streamlit.app/
---

## 🛠 How It Works

The app performs the following steps:

1. **User Inputs**

   * Total user base
   * A/B test group percentage

2. **Random Data Generation**
   Using simulated values for notification delivery, display, and clicks.

3. **A/B Evaluation**

   * Calculates key metrics including delivery rate, display rate, and CTR
   * Determines the winning variant

4. **Visualization**

   * Funnel charts for both campaigns using Plotly
   * Metrics display using Streamlit UI components

5. **Rollout Simulation**
   Applies the winning campaign to the remaining users and summarizes final campaign performance.

---

## 💻 Usage

### Requirements

Install dependencies:

```bash
pip install -r requirements.txt
```

*(If your `requirements.txt` is not present or incomplete — typically it should include `streamlit`, `pandas`, `numpy`, `plotly`)*

### Run the App

```bash
streamlit run app.py
```

---

## 🧠 Example Interface

Once running, the sidebar allows you to:

* Set the total user base
* Choose the A/B test sample size (%)
* Rerun the simulation to generate new data

The main panel shows:

* A/B performance metrics and winner
* Funnel visualizations for both variants
* Rollout results and final summary

---

## 🧩 Code Highlights

✔ **Random data generation** to simulate realistic campaign stats
✔ **Metrics calculation** functions for delivery, display, and CTR
✔ **Streamlit layout** with columns and sections for clear visualization
✔ **Plotly funnel charts** for intuitive comparison

---

## 📚 Technologies Used

| Technology      | Purpose                      |
| --------------- | ---------------------------- |
| 🧪 Python       | Core logic & data generation |
| ✨ Streamlit     | UI & interactivity           |
| 📊 Plotly       | Visualizing campaign funnels |
| 📈 Pandas/Numpy | Data handling & simulation   |

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to fork this repo and submit a pull request.

---

## 📜 License

This project is open source — feel free to adapt it for your own campaigns and learning.

---

If you want, I can also **generate a polished visual cover image**, **requirements file**, or **deployment instructions** (e.g., for Streamlit Community Cloud). Just let me know!
