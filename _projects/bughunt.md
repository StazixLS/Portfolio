---
start_date: "2026-12-09"
end_date: ""
project_type: "lab"
lab_order: 3
title_fr: "BugHunt"
title_en: "BugHunt"
image_en: "/assets/projects/BugHunt/banner-en.svg"
subtitle_fr: "Jeu de programmation · En développement"
subtitle_en: "Coding game · In development"
summary_fr: "Trouver et corriger un bug avant la fin du chrono, seul ou en duel sur du code C++, C# et Python."
summary_en: "Find and fix a bug before time runs out, solo or in a duel, in C++, C# or Python."
tags: ["SvelteKit","TypeScript","Supabase"]
link: ""
link_label_fr: "Voir le site"
link_label_en: "Visit website"
image: "/assets/projects/BugHunt/banner.svg"
favicon: "/assets/projects/BugHunt/icon.svg"
gallery: ["/assets/projects/BugHunt/accueil.png","/assets/projects/BugHunt/solo.png","/assets/projects/BugHunt/duel.png","/assets/projects/BugHunt/classement.png"]
captions_fr: ["Accueil","Partie solo","Duel","Classement"]
captions_en: ["Home","Solo game","Duel","Leaderboard"]
description_fr: |
  Sur la bannière, la fonction doit calculer la moyenne d’une liste de notes. À chaque tour de boucle, `total = n` remplace la somme par la dernière note. Il suffit d’ajouter un `+`. C’est le principe de [BugHunt](#gallery-1).

  ## Gameplay

  En [solo](#gallery-2), on doit repérer une ligne, écrire une correction ou compléter le code. Plus on monte en rang, plus les extraits s’allongent et plus les erreurs sont discrètes. Il y a aussi des [duels](#gallery-3) et un [classement](#gallery-4) par langage.

  <div class="media-compare">
    <figure>
      <a href="#gallery-2"><img src="/assets/projects/BugHunt/solo.png" alt="Un défi en solo" loading="lazy"></a>
      <figcaption>Un défi en solo</figcaption>
    </figure>
  </div>

  ## Comment je prépare les exercices

  Un script part d’un extrait de code et y introduit une erreur connue. Je garde la version correcte pour vérifier la réponse sans exécuter le code envoyé par le joueur. La banque contient environ 1 000 exercices.

  ## Le game feel

  C’est la partie que j’ai envie de pousser sur ce projet. Entre le moment où on repère l’erreur et le passage au défi suivant, il faut avoir le temps de comprendre la correction sans casser le rythme du chrono.

  <div class="media-compare">
    <figure>
      <a href="#gallery-3"><img src="/assets/projects/BugHunt/duel.png" alt="Le duel chronométré" loading="lazy"></a>
      <figcaption>Le duel chronométré</figcaption>
    </figure>
    <figure>
      <a href="#gallery-4"><img src="/assets/projects/BugHunt/classement.png" alt="Le classement par langage" loading="lazy"></a>
      <figcaption>Le classement par langage</figcaption>
    </figure>
  </div>

  ## Où j’en suis

  Je peux tester un duel entre deux onglets du même navigateur. Il me reste notamment à vérifier les exercices C++ et C# à la compilation et à tester le multijoueur en ligne avant de publier le jeu.
description_en: |
  The function in the banner should average a list of grades. Each time through the loop, `total = n` replaces the running total with the latest grade. Adding a single `+` fixes it. That’s the idea behind [BugHunt](#gallery-1).

  ## Gameplay

  In [solo mode](#gallery-2), you identify a line, write a fix or complete a snippet. Higher ranks bring longer snippets and subtler mistakes. You can also play [duels](#gallery-3) and check the [leaderboard](#gallery-4) for each language.

  <div class="media-compare">
    <figure>
      <a href="#gallery-2"><img src="/assets/projects/BugHunt/solo.png" alt="A solo challenge" loading="lazy"></a>
      <figcaption>A solo challenge</figcaption>
    </figure>
  </div>

  ## Building the exercises

  A script takes a working snippet and introduces a known mistake. I keep the original version to check the answer without running player code. The collection has around 1,000 exercises.

  ## Game feel

  This is the part I want to explore most. After spotting a mistake, players need enough time to understand the fix without losing the pace of a timed round.

  <div class="media-compare">
    <figure>
      <a href="#gallery-3"><img src="/assets/projects/BugHunt/duel.png" alt="Timed duel" loading="lazy"></a>
      <figcaption>Timed duel</figcaption>
    </figure>
    <figure>
      <a href="#gallery-4"><img src="/assets/projects/BugHunt/classement.png" alt="Leaderboard by language" loading="lazy"></a>
      <figcaption>Leaderboard by language</figcaption>
    </figure>
  </div>

  ## Current status

  I can test duels between two tabs in the same browser. I still need to compile and check the C++ and C# exercises and test online multiplayer before releasing the game.
---
