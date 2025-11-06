# Demo Notebooks - Data Science & ML Projects

Professional demonstration notebooks showcasing real-world e-commerce data science and machine learning solutions.

**Author:** Johaina Chavez
**Contact:** contact@johainachavez.com
**GitHub:** https://github.com/pipjoy
**LinkedIn:** https://linkedin.com/in/johainach

---

## Notebooks Overview

### 1. CSV Header Normalization with ML
**File:** `01_csv_header_normalization_ml.ipynb`
**Problem:** Multi-vendor CSV integration with inconsistent column naming
**Solution:** SetFit model achieving 87% accuracy on 132 canonical attributes
**Tech Stack:** Python, SetFit, Sentence Transformers, scikit-learn
**Business Impact:** Reduced integration time from 3 weeks to 2 hours per vendor

**Key Features:**
- Multi-language support (Spanish, Portuguese, English)
- Few-shot learning approach
- Production-ready FastAPI deployment
- Real LATAM market data

---

### 2. Product Image Processing Pipeline
**File:** `02_product_image_processing_pipeline.ipynb`
**Problem:** Manual image sourcing and formatting for marketplace requirements
**Solution:** Automated pipeline processing 500 images/minute
**Tech Stack:** Python, Rembg, OpenCV, PIL, MercadoLibre API
**Business Impact:** 40 hours/week time savings, 95% success rate

**Key Features:**
- EAN-based image search
- Automated background removal (U2-Net)
- Marketplace optimization (1000x1000px, <5MB)
- Quality scoring algorithm
- GPU-accelerated batch processing

---

### 3. E-commerce Data Analysis
**File:** `03_ecommerce_data_analysis.ipynb`
**Problem:** Data quality issues in multi-vendor product catalogs
**Solution:** Comprehensive EDA identifying $50K+/month revenue impact
**Tech Stack:** Python, Pandas, Matplotlib, Seaborn, scipy
**Business Impact:** Identified optimization opportunities worth $600K annually

**Key Features:**
- Data quality assessment
- Price distribution analysis
- Vendor performance scoring
- Market comparison (LATAM)
- Stock optimization recommendations
- Correlation analysis

---

## Requirements

```bash
# Core dependencies
pandas>=2.0.0
numpy>=1.24.0
matplotlib>=3.7.0
seaborn>=0.12.0

# Machine Learning
setfit>=1.0.0
sentence-transformers>=2.2.0
scikit-learn>=1.3.0

# Image Processing
Pillow>=10.0.0
opencv-python>=4.8.0
rembg>=2.0.0

# Utilities
requests>=2.31.0
```

Install all dependencies:
```bash
pip install -r requirements.txt
```

---

## Usage

### Running Locally

1. Install Jupyter:
```bash
pip install jupyter
```

2. Launch notebook:
```bash
jupyter notebook 01_csv_header_normalization_ml.ipynb
```

### Running on Google Colab

1. Upload notebook to Google Drive
2. Right-click → Open with → Google Colaboratory
3. Runtime → Change runtime type → GPU (T4 or A100)
4. Run all cells

### Running on Kaggle

1. Create new notebook
2. Import notebook file
3. Enable GPU accelerator
4. Add datasets if needed
5. Run

---

## Production Integration

These notebooks demonstrate techniques used in production systems:

**API Deployment Example:**
```python
# FastAPI endpoint for header mapping
from fastapi import FastAPI
from setfit import SetFitModel

app = FastAPI()
model = SetFitModel.from_pretrained("./models/header_mapper")

@app.post("/map-headers")
async def map_headers(headers: list[str]):
    predictions = model.predict(headers)
    return {"mappings": dict(zip(headers, predictions))}
```

**Docker Deployment:**
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## Dataset Information

Due to proprietary nature, actual datasets are not included. Notebooks demonstrate:
- Data structure and schemas
- Processing pipelines
- Analysis methodologies
- Production deployment patterns

Sample data is generated for demonstration purposes.

---

## Performance Benchmarks

| Task | Hardware | Processing Time | Throughput |
|------|----------|----------------|------------|
| ML Header Mapping | A100 GPU | 1.5-2 hours (15K examples) | <2s/50 headers |
| Background Removal | RTX 3070 Ti | 0.5s/image | 120 images/min |
| Data Analysis | CPU | <1 minute | 15K+ products |

---

## License

These notebooks are provided for demonstration and portfolio purposes.

For commercial use or custom implementations, contact: contact@johainachavez.com

---

## Additional Resources

- **Portfolio:** https://johainachavez.com
- **GitHub Projects:** https://github.com/pipjoy
- **LinkedIn:** https://linkedin.com/in/johainach

---

## Services Available

Interested in similar solutions for your business?

**Data Science & ML:**
- Custom ML model development ($500-1,500)
- Data analysis & visualization ($300-800)
- E-commerce automation ($800-2,000)

**Full-Stack Development:**
- SaaS/Micro-SaaS applications ($1,500-4,000)
- API development and integration
- Dashboard and analytics platforms

Contact: contact@johainachavez.com
