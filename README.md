# Learn Probability Density Functions using Parameterized Non-Linear Model

##  Objective
Estimate the parameters of a Gaussian-like probability density function (PDF) using transformed NO₂ air quality data. The transformation depends on the university roll number.

---

##  Dataset
- **Dataset:** India Air Quality Data  
- **Source:** Kaggle  
- **Feature Used:** `no2`  
- **File Name:** `data.csv`

---

##  Methodology

### Step 1: Transformation
Each NO₂ value \(x\) is transformed as:

z = x + a_r sin(b_r x)

Where:

- a_r = 0.05 × (r mod 7)  
- b_r = 0.3 × ((r mod 5) + 1)  
- r = University Roll Number  

For roll number **102303312**:

- r mod 7 = 2 → a_r = 0.10  
- r mod 5 = 2 → b_r = 0.9  

Final transformation:

z = x + 0.10 sin(0.9x)

---

### Step 2: Probability Density Function

The model:

p̂(z) = c · exp(-λ (z − μ)²)

Where:

- μ = mean of z  
- λ = 1 / (2σ²)  
- c = √(λ / π)  
