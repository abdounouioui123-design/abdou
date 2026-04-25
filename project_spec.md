# Bot Institutionnel de Trading

## 1. Module Technique
Contexte : Le bot doit analyser les marchés en temps réel pour détecter les zones institutionnelles.  
Objectif : Visualiser les charts en live (Daily, H4, H1, M15) et repérer les Killzones, sweeps de liquidité, Order Blocks et FVG.  
Méthode : Connexion API MT5/TradingView, librairies Python (MetaTrader5, Plotly, Pandas).  
Résultat attendu : Générer des signaux clairs (Entrée, SL, TP, Invalidation) avec discipline stricte.

---

## 2. Module Fondamental
Contexte : Les annonces économiques influencent fortement les marchés.  
Objectif : Intégrer un calendrier économique (NFP, CPI, Fed/BCE) et filtrer les trades avant les annonces majeures.  
Méthode : Connexion aux flux RSS/API (ForexFactory, Bloomberg, Reuters).  
Résultat attendu : Réduire les faux setups et améliorer la précision des signaux.

---

## 3. Module Géopolitique
Contexte : Les tensions géopolitiques modifient les biais institutionnels.  
Objectif : Lire les news géopolitiques (guerres, sanctions, crises) et ajuster les signaux.  
Méthode : APIs de news + NLP pour filtrer les mots‑clés (guerre, sanctions, tensions).  
Résultat attendu : Adapter les biais (ex : XAU/USD renforcé en cas de crise).

---

## 4. Module Décisionnel Institutionnel
Contexte : La discipline est essentielle pour maintenir un winrate élevé.  
Objectif : Appliquer des règles codées : Entrée validée seulement si technique + fondamental alignés, SL strict, TP partiel dès TP1.  
Méthode : Journal automatique (SQLite/PostgreSQL), calcul du winrate et du R:R en direct.  
Résultat attendu : Maintenir un winrate de 70–75% avec suivi institutionnel.

---

## 5. Interface & Exécution
Contexte : Le trader doit visualiser et exécuter rapidement les signaux.  
Objectif : Dashboard graphique + connexion MT5 pour exécution automatique.  
Méthode : Flask/Django + React pour interface, notifications via Telegram/Discord.  
Résultat attendu : Alertes instantanées (Entrée, SL, TP) et exécution automatique sur MT5.
