---
start_date: "2026-12-11"
end_date: ""
project_type: "lab"
lab_order: 1
title_fr: "Ichor Deck"
title_en: "Ichor Deck"
subtitle_fr: "Des raccourcis qui changent avec la fenêtre active"
subtitle_en: "Shortcuts that follow the active window"
summary_fr: "Une mini-barre Windows pour piloter la musique, retrouver mes raccourcis et passer d’un outil de dev à l’autre."
summary_en: "A Windows mini bar for controlling music, launching apps and switching between development tools."
tags: ["Windows 11","Rust","Tauri"]
link: "https://ichordeck.pages.dev/"
link_label_fr: "Voir le site"
link_label_en: "Visit website"
image: "/assets/projects/IchorDeck/Cover.webp"
favicon: "/assets/projects/IchorDeck/Icon.png"
gallery: ["/assets/projects/IchorDeck/accueil.png","/assets/projects/IchorDeck/mini.png","/assets/projects/IchorDeck/plugins.png"]
captions_fr: ["Accueil","Mini-barre","Extensions"]
captions_en: ["Home","Mini bar","Plugins"]
description_fr: |
  Quand je travaille sur un jeu, je passe souvent d’Unreal à Perforce, avec Discord et de la musique en fond. J’ai commencé par regrouper les commandes que j’utilisais le plus dans une petite fenêtre, GlassDock. J’ai repris le projet en Rust sous le nom d’Ichor Deck.

  <div class="media-compare">
    <figure>
      <a href="#gallery-1"><img src="/assets/projects/IchorDeck/accueil.png" alt="La fenêtre principale" loading="lazy"></a>
      <figcaption>La fenêtre principale</figcaption>
    </figure>
    <figure>
      <a href="#gallery-3"><img src="/assets/projects/IchorDeck/plugins.png" alt="Le gestionnaire d’extensions" loading="lazy"></a>
      <figcaption>Le gestionnaire d’extensions</figcaption>
    </figure>
  </div>

  ## Deux façons de l’utiliser

  La [fenêtre principale](#gallery-1) regroupe les lanceurs, la musique et les outils. Quand je veux garder de la place pour l’éditeur, je passe en [mini-barre](#gallery-2). Je peux changer de morceau sans avoir à retrouver la fenêtre du lecteur.

  <div class="media-compare">
    <figure>
      <a href="#gallery-2"><img src="/assets/projects/IchorDeck/mini.png" alt="Les commandes de lecture en mode mini-barre" loading="lazy"></a>
      <figcaption>Les commandes de lecture en mode mini-barre</figcaption>
    </figure>
  </div>

  ## Côté code

  Pour la musique, je récupère la session multimédia de Windows. Pour les raccourcis, j’ai fait un système de profils enregistrés dans des fichiers `.icdeck`. Je peux garder un profil actif ou l’associer à une application pour qu’il se charge quand elle passe au premier plan.

  ## Les extensions

  Je n’ai pas besoin des mêmes commandes sur Unity et sur Unreal. Les [extensions](#gallery-3) permettent de choisir les outils et les widgets à afficher. On peut aussi changer le thème de la fenêtre.
description_en: |
  When I work on a game I switch between Unreal and Perforce, usually with Discord and music in the background. I started by putting my most-used controls into a small window called GlassDock. I rebuilt it in Rust as Ichor Deck.

  <div class="media-compare">
    <figure>
      <a href="#gallery-1"><img src="/assets/projects/IchorDeck/accueil.png" alt="Main window" loading="lazy"></a>
      <figcaption>Main window</figcaption>
    </figure>
    <figure>
      <a href="#gallery-3"><img src="/assets/projects/IchorDeck/plugins.png" alt="Plugin manager" loading="lazy"></a>
      <figcaption>Plugin manager</figcaption>
    </figure>
  </div>

  ## Two ways to use it

  The [main window](#gallery-1) groups launchers, music and tools. When I want more room for the editor, I switch to the [mini bar](#gallery-2). I can skip a track without digging out the music player.

  <div class="media-compare">
    <figure>
      <a href="#gallery-2"><img src="/assets/projects/IchorDeck/mini.png" alt="Playback controls in mini bar mode" loading="lazy"></a>
      <figcaption>Playback controls in mini bar mode</figcaption>
    </figure>
  </div>

  ## Under the hood

  I read the active Windows media session for playback controls. For shortcuts, I built a profile system using `.icdeck` files. I can pin a profile or associate it with an application so it loads when that app comes to the foreground.

  ## Plugins

  I use different commands in Unity and Unreal. The [plugins panel](#gallery-3) lets me choose which tools and widgets to display and customise the window theme.
---
