# 🚀 HOW TO RUN CLASSINEWS - STEP BY STEP GUIDE

## Prerequisites Check
Before starting, make sure you have:
- ✅ Python installed (Python 3.8 or higher)
- ✅ Web browser (Chrome, Edge, Firefox, etc.)

---

## STEP 1: Install Required Libraries

Open **Command Prompt** or **PowerShell** and run:

```bash
cd C:\Users\shali\OneDrive\Gen_ai_proj\Gen_ai_proj\ClassiNews\backend
pip install -r requirements.txt
```

**What this does:** Installs all Python packages needed (FastAPI, scikit-learn, pandas, NLTK, etc.)

**Expected output:** You should see "Successfully installed..." messages

---

## STEP 2: Train the Model (First Time Only)

**Note:** If you already have `model.pkl` and `preprocess.pkl` in the `backend` folder, you can skip this step.

### Recommended: Using AG News Training Script

1. Open **Command Prompt** or **PowerShell**
2. Navigate to notebooks folder:
   ```bash
   cd C:\Users\shali\OneDrive\Gen_ai_proj\Gen_ai_proj\ClassiNews\notebooks
   ```
3. Run the training script:
   ```bash
   python ag_news_training.py
   ```
4. Wait for it to complete (takes 2-3 minutes)
5. You should see messages about:
   - Loading dataset
   - Preprocessing text
   - Training model
   - Saving model to backend folder

### Alternative: Using Jupyter Notebook

1. Open Jupyter Notebook
2. Navigate to: `Gen_ai_proj/ClassiNews/notebooks/news_classification_model.ipynb`
3. Run all cells (Cell → Run All)
4. Wait for completion

**What this does:** Trains a Multinomial Naive Bayes model with 92% accuracy and saves it to `backend/model.pkl` and `backend/preprocess.pkl`

**Categories trained:** 5 categories - Sports, Technology, Politics, Finance, Entertainment

---

## STEP 3: Start the Backend Server

1. Open a **NEW Command Prompt** or **PowerShell** window
2. Navigate to backend folder:
   ```bash
   cd C:\Users\shali\OneDrive\Gen_ai_proj\Gen_ai_proj\ClassiNews\backend
   ```
3. Start the server:
   ```bash
   python app.py
   ```

**What you should see:**
```
Loading model and preprocessor...
Model and preprocessor loaded successfully!
Model categories: ['Sports' 'Technology' 'Politics' 'Finance' 'Entertainment']
INFO:     Started server process [xxxx]
INFO:     Uvicorn running on http://0.0.0.0:8002
```

**IMPORTANT:** 
- ✅ Keep this window OPEN (don't close it)
- ✅ The server is now running on `http://localhost:8002`
- ✅ You'll see this window showing server logs

---

## STEP 4: Open the Dashboard in Browser

### Method 1: Direct File Open (Easiest)
1. Open **File Explorer**
2. Navigate to: `C:\Users\shali\OneDrive\Gen_ai_proj\Gen_ai_proj\ClassiNews\frontend`
3. **Double-click** on `dashboard.html`
4. It will open in your default browser (Chrome, Edge, etc.)

### Method 2: Using Chrome Directly
1. Open **Google Chrome**
2. Press `Ctrl + O` (or File → Open)
3. Navigate to: `C:\Users\shali\OneDrive\Gen_ai_proj\Gen_ai_proj\ClassiNews\frontend\dashboard.html`
4. Click **Open**

**What you should see:**
- A beautiful purple gradient navbar with "ClassiNews" branding
- A welcome card explaining the project
- 4 stats cards showing accuracy, categories, etc.
- A classification form on the left
- Quick actions and category breakdown on the right
- An empty "Recent Articles" section

---

## STEP 5: Test the Application

### Quick Test with Sample Articles
1. Click the **"Load Sample Articles"** button
2. You should instantly see 10 pre-classified articles appear in the grid
3. Try filtering them by clicking the category dropdown
4. Delete an article using the trash icon

### Test Classification
1. Paste this text in the "Article Content" box:
   ```
   Apple announced its new AI-powered chip that will revolutionize mobile computing and bring advanced machine learning capabilities to smartphones worldwide.
   ```
2. Click the **" Classify & Save"** button
3. Wait 1-2 seconds
4. A modal should appear showing:
   - **Category:** Technology
   - **Confidence:** ~95%+
5. Click **"Save Article"** to add it to the dashboard
6. The article should appear in the Recent Articles grid

**More Test Examples:**
- "The local football team won the championship after an incredible season of victories" → **Sports** (~92%)
- "Stock markets reached an all-time high today as investors showed confidence in the economy" → **Finance** (~90%)
- "The government announced new policies to boost economic growth and create jobs" → **Politics** (~93%)
- "The latest blockbuster movie broke box office records worldwide in its opening weekend" → **Entertainment** (~91%)

---

## 🎯 QUICK START (If Everything is Already Set Up)

If you've already trained the model and installed libraries:

1. **Open Terminal:** Start backend server
   ```bash
   cd C:\Users\shali\OneDrive\Gen_ai_proj\Gen_ai_proj\ClassiNews\backend
   python app.py
   ```

2. **Open Browser:** Double-click `frontend/dashboard.html`

3. **Test:** Click "Load Sample Articles" or paste your own article and click "Classify & Save"

---

## ❌ Troubleshooting

### Problem: "ModuleNotFoundError" when running app.py
**Solution:** Install requirements again
```bash
cd C:\Users\shali\OneDrive\Gen_ai_proj\Gen_ai_proj\ClassiNews\backend
pip install -r requirements.txt
```

### Problem: "Model files not found" error
**Solution:** Train the model first (Step 2)
```bash
cd C:\Users\shali\OneDrive\Gen_ai_proj\Gen_ai_proj\ClassiNews\notebooks
python ag_news_training.py
```

### Problem: Frontend shows "Unable to connect to server" or "Backend server is not running"
**Solution:** 
- Make sure backend server is running (Step 3)
- Check if you see "Uvicorn running on http://0.0.0.0:8002" in the terminal
- Try refreshing the browser page (Ctrl+Shift+R or Cmd+Shift+R)
- Check if port 8002 is blocked by firewall

### Problem: Port 8002 already in use
**Solution:** 
- Close any other Python processes using port 8002
- Or kill the process: 
  ```bash
  # On Windows
  netstat -ano | findstr :8002
  taskkill /PID <process_id> /F
  ```

### Problem: Dashboard styles not loading
**Solution:** 
- Make sure both `dashboard.css` and `dashboard-fixes.css` exist in the `frontend/` folder
- Clear browser cache (Ctrl+Shift+Delete)
- Hard refresh the page (Ctrl+Shift+R)

### Problem: Browser shows CORS error
**Solution:** The CORS is already enabled in `app.py`. Make sure backend is running on port 8002.

### Problem: Classification not working / No modal appears
**Solution:**
- Open browser console (F12 → Console tab)
- Look for error messages
- Make sure JavaScript is enabled
- Try a different browser

---

## 📋 Checklist

Before running, make sure:
- [ ] Python 3.8+ is installed
- [ ] Libraries are installed (`pip install -r requirements.txt`)
- [ ] Model files exist (`backend/model.pkl` and `backend/preprocess.pkl`)
- [ ] Backend server is running (you see "Uvicorn running on http://0.0.0.0:8002")
- [ ] `dashboard.html` is opened in browser
- [ ] Both `dashboard.css` and `dashboard-fixes.css` files exist in `frontend/` folder
- [ ] Both backend and frontend are running at the same time

---

## 🎉 Success Indicators

You'll know it's working when:
1. ✅ Backend terminal shows: "Uvicorn running on http://0.0.0.0:8002"
2. ✅ Browser shows the beautiful purple-themed ClassiNews dashboard
3. ✅ Clicking "Load Sample Articles" populates the dashboard with 10 articles
4. ✅ When you paste text and click "Classify & Save", a modal appears with category and confidence
5. ✅ The article appears in the Recent Articles grid after clicking "Save Article"
6. ✅ Category filter dropdown works correctly
7. ✅ Stats update dynamically (Total Articles count, Category Breakdown)

---

## 🎨 Dashboard Features Overview

### Main Features:
- **Classification Form** - Paste article content and get instant AI classification
- **Sample Articles** - Load 10 pre-classified examples with one click
- **Category Filter** - Filter articles by Sports, Technology, Politics, Finance, or Entertainment
- **Category Breakdown** - See how many articles are in each category
- **Stats Bar** - View model accuracy (92%), total categories (5), total articles, and processing time
- **Article Cards** - Beautiful cards with category badges, snippets, confidence scores, and timestamps
- **Modal Results** - Elegant modal showing classification results before saving
- **About Button** - Learn about the project and technology

### Categories with Icons:
- 🏆 **Sports** - Green gradient badge
- 💻 **Technology** - Purple gradient badge
- 🏛️ **Politics** - Red gradient badge
- 💰 **Finance** - Orange gradient badge
- 🎬 **Entertainment** - Pink gradient badge

---

## 📞 Need Help?

If you're still having issues:
1. Check that the backend server terminal window is open and running
2. Check browser console (Press F12 → Console tab) for errors
3. Make sure both backend and frontend are running simultaneously
4. Verify you're using `dashboard.html` (not `index.html`)
5. Check that model files exist in `backend/` folder
6. Try restarting both backend server and browser

**Common Files to Check:**
- `backend/model.pkl` - Should exist (trained model)
- `backend/preprocess.pkl` - Should exist (TF-IDF vectorizer)
- `frontend/dashboard.html` - Main dashboard file
- `frontend/dashboard.css` - Main styles
- `frontend/dashboard-fixes.css` - Additional styles
- `frontend/dashboard.js` - Dashboard functionality

---

**Happy Classifying! 📰✨**
