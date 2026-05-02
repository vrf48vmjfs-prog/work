# Vercel Setup pour CashGen

## 1. Emplacement du projet
Ton projet est dans le dossier :

- `/Users/saraleghtas/CashGen`

## 2. Fichiers présents
- `index.html`
- `style.css`
- `api/generate.js`
- `vercel.json`
- `VERCEL-SETUP.md`

## 3. Ce que tu dois mettre dans Vercel
### 3.1. Variable d'environnement
Tu dois ajouter une seule clé dans Vercel :

- Nom : `OPENAI_API_KEY`
- Valeur : ta clé OpenAI (par exemple `sk-...`)

OU

- Nom : `ANTHROPIC_API_KEY`
- Valeur : ta clé Anthropic

> Tu n'as besoin que d'une seule clé, pas des deux.

### 3.2. Où la mettre
1. Ouvre ton projet sur https://vercel.com
2. Clique sur `Settings`
3. Clique sur `Environment Variables`
4. Ajoute :
   - `Name` : `OPENAI_API_KEY`
   - `Value` : ta clé OpenAI
   - `Environment` : `Production`
5. Clique sur `Save`

Si tu préfères Anthropic, ajoute à la place :
- `Name` : `ANTHROPIC_API_KEY`
- `Value` : ta clé Anthropic

## 4. Déployer le projet
Ouvre un terminal et exécute :

```bash
cd /Users/saraleghtas/CashGen
vercel login
vercel
```

## 5. Tester localement
Tu peux lancer :

```bash
cd /Users/saraleghtas/CashGen
vercel dev
```

Puis ouvre `http://127.0.0.1:3000`.

## 6. Pourquoi c'est nécessaire
Le fichier `api/generate.js` est le code qui appelle l'IA.
Sans la variable `OPENAI_API_KEY` ou `ANTHROPIC_API_KEY`, le site ne pourra pas générer d'idées.

## 7. Exemple clair
- Si tu as une clé OpenAI, ajoute `OPENAI_API_KEY`.
- Si tu as une clé Anthropic, ajoute `ANTHROPIC_API_KEY`.

Ne partage jamais ta clé en public.
