---
start_date: "2026-11-19"
end_date: ""
project_type: "lab"
lab_order: 2
title_fr: "Boostpad Coach"
title_en: "Boostpad Coach"
subtitle_fr: "Analyse de replays Rocket League"
subtitle_en: "Rocket League replay analysis"
summary_fr: "Je charge mes replays dans le navigateur pour revoir mes rotations, repérer mes erreurs et choisir quoi travailler à l’entraînement."
summary_en: "I load replays in the browser to review rotations, identify mistakes and decide what to practise."
tags: ["JavaScript","WebAssembly","Cloudflare Workers"]
link: "https://boostpad-coach.sev-richardnam.workers.dev/"
link_label_fr: "Voir le site"
link_label_en: "Visit website"
image: "/assets/projects/Boostpad/Cover.webp"
favicon: "/assets/projects/Boostpad/icon-192.png"
gallery: ["/assets/projects/Boostpad/Accueil.png","/assets/projects/Boostpad/rapport.webp","/assets/projects/Boostpad/serie.webp","/assets/projects/Boostpad/a-toi.webp"]
gallery_en: [null, "/assets/projects/Boostpad/rapport-en.webp", "/assets/projects/Boostpad/serie-en.webp", "/assets/projects/Boostpad/a-toi-en.webp"]
captions_fr: ["Import du replay","Conseils","Série de matchs","À toi de jouer"]
captions_en: ["Replay import","Coaching tips","Match series","Your turn"]
description_fr: |
  Quand je revois un but encaissé sur Rocket League, ce qui m’intéresse, c’est souvent ce que j’ai fait quelques secondes avant. Est-ce que je devais aller au ballon ou laisser mon coéquipier jouer ?

  ## Du replay à l’entraînement

  Je dépose un ou plusieurs fichiers `.replay` sur la [page d’accueil](#gallery-1). Je peux ensuite revoir les déplacements sur le terrain en 2D ou en 3D. Le [rapport](#gallery-2) me renvoie aux actions à revoir et propose des exercices. Sur une [série de matchs](#gallery-3), je peux voir si la même erreur revient.

  <div class="media-compare">
    <figure>
      <a href="#gallery-2"><img src="/assets/projects/Boostpad/rapport.webp" alt="Les conseils après un match" loading="lazy"></a>
      <figcaption>Les conseils après un match</figcaption>
    </figure>
    <figure>
      <a href="#gallery-3"><img src="/assets/projects/Boostpad/serie.webp" alt="Les tendances sur plusieurs matchs" loading="lazy"></a>
      <figcaption>Les tendances sur plusieurs matchs</figcaption>
    </figure>
  </div>

  ## Côté code

  J’utilise `subtr-actor` compilé en WebAssembly pour lire le replay dans le navigateur. La lecture se fait dans un Web Worker pour que l’interface reste utilisable pendant l’analyse. Les règles qui produisent les conseils tournent côté serveur.

  ## À toi de jouer

  Dans le [quiz](#gallery-4), la lecture s’arrête juste avant une décision. On choisit qui doit aller au ballon, puis on regarde comment l’action s’est réellement terminée.
description_en: |
  When I watch a goal I conceded in Rocket League, I’m often more interested in what I did a few seconds earlier. Should I have gone for the ball or let my teammate take it?

  ## From replay to practice

  I drop one or more `.replay` files on the [home page](#gallery-1). I can watch player movement in 2D or 3D. The [report](#gallery-2) links back to specific plays and suggests drills. Looking at a [series of matches](#gallery-3) helps me spot recurring mistakes.

  <div class="media-compare">
    <figure>
      <a href="#gallery-2"><img src="/assets/projects/Boostpad/rapport-en.webp" alt="Advice after a match" loading="lazy"></a>
      <figcaption>Advice after a match</figcaption>
    </figure>
    <figure>
      <a href="#gallery-3"><img src="/assets/projects/Boostpad/serie-en.webp" alt="Trends across matches" loading="lazy"></a>
      <figcaption>Trends across matches</figcaption>
    </figure>
  </div>

  ## Under the hood

  I use `subtr-actor` compiled to WebAssembly to read replays in the browser. Parsing runs in a Web Worker so the interface stays responsive. The coaching rules run on the server.

  ## Your turn

  In the [quiz](#gallery-4), playback stops just before a decision. You choose who should go for the ball, then watch how the play actually unfolded.
---
