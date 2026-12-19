---
start_date: "2026-01-30"
end_date: "2026-02-01"
duration_fr: "Jam"
duration_en: "Jam"
project_type: "gamejam"
title_fr: "Masked"
title_en: "Masked"
tags: ["Unreal Engine 5","C++","StateTree"]
link: "https://globalgamejam.org/games/2026/masked-1"
link_label_fr: "Global Game Jam"
link_label_en: "Global Game Jam"
full_cover: true
image: "/assets/projects/Masked/Cover.webp"
favicon: "/assets/projects/Masked/Icon.svg"
video: ""
video_embed: ""
gallery:
  - "/assets/projects/Masked/Combat.mp4"
  - "/assets/projects/Masked/Projectiles.mp4"
  - "/assets/projects/Masked/Menu.jpg"
captions_fr: ["Combat","Projectiles","Menu"]
captions_en: ["Combat","Projectiles","Menu"]
subtitle_fr: "Jeu de tir en vue du dessus · Global Game Jam"
summary_fr: "J’ai programmé le système de tir et les IA de ce jeu de jam où les ennemis sont des masques."
role_fr: "Gameplay et IA"
subtitle_en: "Top-down shooter · Global Game Jam"
summary_en: "I programmed shooting and enemy AI in a jam game where you fight masks."
role_en: "Gameplay and AI"
description_fr: |
  Masked est un jeu de tir en vue du dessus qu’on a commencé à la Global Game Jam. On nettoie les salles une par une en tirant sur des masques. On vise à la souris et les masques nous tirent dessus aussi ([aperçu](#gallery-1)).

  ## Mon rôle

  Je me suis occupé des IA et d’une partie du gameplay. Ce dont je suis le plus fier sur ce projet, c’est le composant de tir (`UShootComponent`). Vu le nombre de choses qui tirent dans ce jeu, on s’en est servi un peu partout.

  On peut régler la vitesse des projectiles, leurs dégâts, leur durée de vie et le temps entre deux tirs. Pour une salve, on peut aussi donner plusieurs angles de tir et décaler les départs. Avec le même composant, on peut donc tirer tous les projectiles d’un coup en éventail ou les faire partir les uns après les autres ([aperçu](#gallery-2)).

  ## Après la jam

  On a repris le projet à quelques-uns pour corriger des bugs et le passer en C++. C’est là que j’ai retravaillé les IA avec les State Trees d’Unreal. Les ennemis ont plusieurs patterns d’attaque en fonction de la vie qu’il leur reste.

  ## Défis techniques

  Le debug des IA. Par moments je ne comprenais vraiment pas ce qu’elles faisaient. J’y ai passé pas mal de temps, mais quand on voit enfin l’ennemi enchaîner les bonnes attaques, c’est très satisfaisant.

  ## Ce que j’en ai retenu

  J’ai adoré l’ambiance de la jam. On a quasiment fait une nuit blanche. Niveau productivité, on a fait mieux, mais j’en garde un très bon souvenir.
description_en: |
  Masked is a top-down shooter we started at the Global Game Jam. You clear rooms full of masks, aiming with the mouse. The masks shoot back too ([gameplay](#gallery-1)).

  ## My role

  I worked on the AI and part of the gameplay. The shooting component (`UShootComponent`) is what I’m proudest of. Just about everything in this game fires projectiles, so we ended up using it all over the place.

  You can set projectile speed, damage, lifetime and the cooldown between shots. For a volley, you can also set several firing angles and a delay between projectiles. The same component can fire a whole fan of bullets at once or send them out one after another ([preview](#gallery-2)).

  ## After the jam

  A few of us picked the project back up to fix bugs and move it to C++. That’s when I reworked the AI with Unreal’s State Trees. Enemies switch attack patterns depending on how much health they have left.

  ## Technical challenges

  Debugging the AI. Sometimes I honestly couldn’t tell what the enemies were doing. It took a while, but seeing them finally chain the right attacks together was really satisfying.

  ## What I took away from it

  I loved the atmosphere at the jam. We stayed up almost the entire night. It wasn’t our most productive stretch, but it’s one of my favourite memories.
---
