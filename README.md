# 🧩 Word Ladder Game

A full-stack application that demonstrates the **Word Ladder problem** using a Python backend and a modern frontend interface.

The project finds the shortest transformation sequence from a start word to an end word such that:
- Only one letter can be changed at a time
- Each transformed word must exist in the dictionary

---

## 🚀 Features

- 🔍 Find shortest transformation sequence (Word Ladder)
- ⚡ Fast backend using optimized logic
- 🎨 Interactive frontend UI
- 📚 Uses dictionary file (`words.txt`)
- 🧪 Includes test cases for validation

---

## 🛠️ Tech Stack

### Backend
- Python
- Flask / FastAPI (based on implementation)
- BFS Algorithm (for shortest path)

### Frontend
- React.js
- Tailwind CSS

---

## 🧠 How It Works

The Word Ladder problem is solved using **Breadth-First Search (BFS)**:

1. Start from the initial word  
2. Change one letter at a time  
3. Check if the new word exists in the dictionary  
4. Continue until the target word is reached  
5. Return the shortest transformation path  
   
---

## 📁 Important Files
word_ladder.py → Core algorithm logic
words.txt → Dictionary dataset
app.py → API endpoints
test.py → Test cases

---

## 💡 Future Improvements
Add animations for transformation steps
Support larger dictionaries
Optimize performance using bidirectional BFS
Deploy on cloud (Render / Vercel / AWS)

---

## 👨‍💻 Author
Vansh Sharma

---

⭐ If you like this project, consider giving it a star!