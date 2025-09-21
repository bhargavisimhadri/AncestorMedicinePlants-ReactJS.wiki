# 🌿 Ancestor Medicine Plants — ReactJS Project Wiki

Welcome to the wiki for the AncestorMedicinePlants-ReactJS project!  
This site helps you get started, contribute, and understand the purpose of the app.

## Pages

- [Getting Started](Getting-Started)
- [Adding New Plants](Adding-New-Plants)
- [Data Format](Data-Format)
- [FAQ](FAQ)
````

````markdown name=Getting-Started.md
# Getting Started

This project is a React web app for searching and learning about ancient medicinal plants.

## Quickstart

1. **Clone or Download the Repository**
2. **Install dependencies**
   ```bash
   npm install
   ```
3. **Start the Development Server**
   ```bash
   npm run dev
   ```
4. **Open the App**
   - Visit the localhost URL shown in your terminal.
````

````markdown name=Adding-New-Plants.md
# Adding New Plants

You can add your own medicinal plants to the app!

1. Open `src/data/plants.json` in your code editor.
2. Add a new plant entry using this format:
   ```json
   {
     "name": "Ashwagandha",
     "scientificName": "Withania somnifera",
     "uses": "Stress relief, immune support",
     "region": "India"
   }
   ```

3. Save the file and restart the app to see your changes.
````

````markdown name=Data-Format.md
# Data Format

All plant data is stored in `src/data/plants.json`.

Each entry should have:
- `name`
- `scientificName`
- `uses`
- `region`

Example:
```json
{
  "name": "Neem",
  "scientificName": "Azadirachta indica",
  "uses": "Antibacterial, skin treatment",
  "region": "South Asia"
}
```
````

````markdown name=FAQ.md
# FAQ

### Can I add more fields to plant entries?
Yes! For example, you may add `"image"`, `"description"`, etc.

### Is this project mobile-friendly?
Yes, thanks to Tailwind CSS for responsive design.

### How do I get help?
Open an issue in the repo or contact the maintainer.

### How do I contribute?
Fork the repo, make changes, and submit a pull request.
````

---