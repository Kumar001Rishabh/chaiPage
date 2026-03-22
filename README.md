# chaiPage
## 🌐 How This Project Uses ChaiWind (CDN Setup)

This demo project uses the ChaiWind engine via CDN instead of a local file.
This demonstrates that the engine is reusable and can be plugged into any project.

---

## 🔗 CDN Link

The engine is loaded using jsDelivr:

<script src="https://cdn.jsdelivr.net/gh/Kumar001Rishabh/ChaiWind@v1.0.0/chaiEngine.js"></script>

This pulls the JavaScript file directly from the GitHub repository.

---

## 📦 Source Repository

GitHub Repository:
https://github.com/Kumar001Rishabh/ChaiWind

---

## ⚙️ How It Works in This Project

1. The CDN script is added to the HTML file
2. When the page loads, the engine automatically runs
3. It scans the DOM for all `chai-*` classes
4. Each class is parsed and converted into inline styles
5. Styles are applied dynamically to elements
6. Original utility classes are removed

---

## 🧪 Example from This Project

```html id="cdn-example"
<div class="chai-p-20 chai-bg-black chai-text-white chai-rounded-10">
    Hello ChaiWind 🚀
</div>
```

This gets converted internally to:

* padding: 20px
* background-color: black
* color: white
* border-radius: 10px

---

## 🚀 Why CDN is Used

* No installation required
* Works instantly in any HTML project
* Demonstrates real-world usability
* Keeps the demo clean (no local JS dependency)

---

## 🔄 Versioning

This project uses a versioned CDN:

v1.0.0

This ensures:

* Stability (no breaking changes)
* Consistent behavior across deployments

---

## 📝 Notes

* No local copy of the engine is used in this demo
* All styles are applied dynamically via JavaScript
* The system works entirely through class-based patterns

---

## 🔗 Links

Deployed Project:
https://chai-page.vercel.app/

Engine Repo:
https://github.com/Kumar001Rishabh/ChaiWind

CDN:
https://cdn.jsdelivr.net/gh/Kumar001Rishabh/ChaiWind@v1.0.0/chaiEngine.js
