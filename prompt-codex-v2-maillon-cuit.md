# Le Maillon Cuit — Prompt Codex v2 (version finale complète)

## Instructions Codex

Génère l'intégralité du projet dans le dossier courant.
Crée chaque fichier en entier. Ne résume pas, ne saute rien.
Commence par la structure, puis le serveur, puis le client.

---

## Présentation du jeu

**"Le Maillon Cuit"** est un jeu de soirée multijoueur en temps réel.
Inspiré du Maillon Faible avec une mécanique alcool.

Chaque joueur choisit **2 spécialisations** avant la partie parmi :
Histoire/Géo · Cinéma · Sociologie · Drama · Culture G · Vie en général

Pendant une manche, les joueurs répondent à des questions en chaîne.
L'algorithme de sélection des questions favorise les spécialisations des joueurs
(**+40% de chances** de tomber sur une question dans sa catégorie quand c'est son tour).

La catégorie **Drama** est alimentée par les questions personnelles du MJ.

La manche se termine quand **le timer arrive à 0 OU quand la chaîne atteint
le maximum défini par le MJ** (le premier des deux événements).

Les joueurs votent pour éliminer le(s) maillon(s) cuit(s).
**Seul le gagnant final** dépense les points — le cumul de toutes les manches —
pour composer un cocktail en boutique. Les perdants ne peuvent rien acheter.

---

## Stack technique

```
Monorepo npm workspaces — 3 packages :

packages/shared   → types TypeScript partagés
packages/server   → Node.js 20 + Express + Socket.io
packages/client   → React 18 + TypeScript + Vite + Tailwind CSS v4

Libs supplémentaires :
- Zustand (state management client)
- React Router v6
- qrcode (npm) — QR codes côté client
- socket.io + socket.io-client
- uuid
- concurrently (dev)
```

---

## Structure complète du projet

```
maillon-cuit/
├── package.json
├── packages/
│   ├── shared/
│   │   ├── package.json
│   │   └── src/
│   │       └── types.ts
│   ├── server/
│   │   ├── package.json
│   │   └── src/
│   │       ├── index.ts
│   │       ├── roomManager.ts
│   │       ├── socketHandlers.ts
│   │       ├── serializers.ts
│   │       ├── data/
│   │       │   └── questions.js        ← NE PAS MODIFIER
│   │       └── utils/
│   │           └── roomCode.ts
│   └── client/
│       ├── package.json
│       ├── index.html
│       ├── vite.config.ts
│       ├── tailwind.config.ts
│       └── src/
│           ├── main.tsx
│           ├── App.tsx
│           ├── pages/
│           │   ├── Home.tsx
│           │   ├── GM.tsx
│           │   └── Player.tsx
│           ├── components/
│           │   ├── Timer.tsx
│           │   ├── TimerBar.tsx
│           │   ├── ChainMeter.tsx
│           │   ├── PotDisplay.tsx
│           │   ├── ShotButton.tsx
│           │   ├── QuestionCard.tsx
│           │   ├── PlayerCard.tsx
│           │   ├── VoteGrid.tsx
│           │   ├── ShopItem.tsx
│           │   ├── GlassAnimation.tsx
│           │   ├── ChainHistory.tsx
│           │   ├── QRCode.tsx
│           │   ├── ScoreBoard.tsx
│           │   ├── ChainTierEditor.tsx
│           │   ├── DotScore.tsx
│           │   ├── FlashOverlay.tsx
│           │   ├── SpecPicker.tsx
│           │   ├── MyTurnView.tsx
│           │   ├── WaitingView.tsx
│           │   ├── MyTurnFinalView.tsx
│           │   └── WaitingFinalView.tsx
│           ├── store/
│           │   └── gameStore.ts
│           ├── hooks/
│           │   ├── useSocket.ts
│           │   └── useKeyboard.ts
│           └── styles/
│               └── globals.css
└── README.md
```

---

## Fichier questions.js — copier tel quel, ne jamais modifier

`packages/server/src/data/questions.js` :

```js
// Catégories disponibles : 'histoire' | 'cinema' | 'socio' | 'drama' | 'culture' | 'vie'

const MASTER_QUESTIONS = [
  // Culture générale
  { q: "En quelle année a été signée la chute du Mur de Berlin ?", r: "1989", cat: "culture" },
  { q: "Quel philosophe a écrit 'Le Contrat Social' ?", r: "Rousseau", cat: "culture" },
  { q: "Quel pays a rejoint l'OTAN en 2024 ?", r: "La Suède", cat: "culture" },
  { q: "Que faut-il ajouter à un hamburger pour obtenir un cheeseburger ?", r: "Du fromage", cat: "culture" },
  { q: "Quel oiseau dont le nom commence par P peut être dressé pour porter des messages ?", r: "Un pigeon", cat: "culture" },
  { q: "Tu participes à une course, tu doubles le second. En quelle position arrives-tu ?", r: "Second", cat: "culture" },
  { q: "Vrai ou faux : Nagui a présenté N'oubliez pas les paroles ?", r: "Vrai", cat: "culture" },
  { q: "Si j'appelle le 36.30 qui répondra au téléphone ?", r: "Le Père Noël", cat: "culture" },
  { q: "Quel est le plus grand organe du corps humain ?", r: "La peau", cat: "culture" },
  { q: "Quel est le groupe sanguin le plus rare ?", r: "AB négatif", cat: "culture" },
  { q: "Quelle lettre représente le 5 en chiffres romains ?", r: "V", cat: "culture" },
  { q: "La gourmandise est-elle l'un des sept péchés capitaux ?", r: "Vrai", cat: "culture" },
  { q: "En France, pour voter, les électeurs sont à l'abri des regards dans un... ?", r: "Un isoloir", cat: "culture" },
  { q: "Combien y a-t-il de trimestres dans une année ?", r: "4", cat: "culture" },
  { q: "Selon l'expression, quel animal a-t-on dans la gorge quand on est enroué ?", r: "Un chat", cat: "culture" },
  { q: "Quel animal est gracié chaque année par le président des États-Unis lors de Thanksgiving ?", r: "La dinde", cat: "culture" },
  { q: "Quelle organisation internationale a son siège au Palais des Nations à Genève ?", r: "L'ONU", cat: "culture" },
  { q: "Vrai ou faux : l'Union européenne compte 27 pays ?", r: "Vrai", cat: "culture" },
  { q: "Quel fruit à coque parfume la tablette de chocolat Dubaï qui a connu le succès en 2025 ?", r: "La pistache", cat: "culture" },
  { q: "Complétez : Plus on est de fous, plus on... ?", r: "Rit", cat: "culture" },
  { q: "Qu'est-ce qui peut être de Bayonne, de Parme ou de Paris au rayon charcuterie ?", r: "Du jambon", cat: "culture" },
  { q: "Quelle figure géométrique possédant trois côtés peut être isocèle ou équilatérale ?", r: "Un triangle", cat: "culture" },
  { q: "Sur l'autoroute, par temps sec et clair, la vitesse est limitée à combien ?", r: "130 km/h", cat: "culture" },
  { q: "Les magazines paraissant deux fois par mois sont-ils des bimensuels ou des bimestriels ?", r: "Bimensuels", cat: "culture" },
  { q: "Quelle est la boisson la plus consommée au monde après l'eau ?", r: "Le thé", cat: "culture" },

  // Cinéma / Séries
  { q: "Quel est le nom de la nation africaine fictive dans Black Panther ?", r: "Wakanda", cat: "cinema" },
  { q: "Quelle série Netflix cartonne en ce moment avec une saison sortie en 3 parties ?", r: "Stranger Things", cat: "cinema" },
  { q: "Vrai ou faux : Jean Dujardin est le seul acteur français à avoir remporté l'Oscar du meilleur acteur ?", r: "Vrai", cat: "cinema" },
  { q: "Combien y a-t-il de films du Seigneur des anneaux ?", r: "3", cat: "cinema" },
  { q: "Sous quel nom l'actrice née Norma Jeane Mortenson est-elle connue ?", r: "Marilyn Monroe", cat: "cinema" },
  { q: "De quel dessin animé français Ladybug et Chat Noir sont-ils les héros ?", r: "Miraculous", cat: "cinema" },
  { q: "Vrai ou faux : le premier iPhone a été commercialisé en 2007 ?", r: "Vrai", cat: "cinema" },
  { q: "D'après son tube DJ, quelle rappeuse n'était pas une bombe latine, ni une blonde platine ?", r: "Diam's", cat: "cinema" },

  // Histoire
  { q: "Qui a peint 'Guernica' ?", r: "Picasso", cat: "histoire" },
  { q: "Qui a été la première femme à recevoir un prix Nobel en 1903 ?", r: "Marie Curie", cat: "histoire" },
  { q: "Quel est le nom le plus populaire du portrait intitulé La Gioconda ?", r: "La Joconde", cat: "histoire" },
  { q: "En quelle année la première pilule contraceptive a-t-elle été mise à disposition en France ?", r: "1967", cat: "histoire" },
  { q: "Pour Napoléon, la bataille de Waterloo fut-elle une victoire ou une défaite ?", r: "Une défaite", cat: "histoire" },
  { q: "En France, comment appelait-on le mandat présidentiel d'une durée de sept ans ?", r: "Un septennat", cat: "histoire" },
  { q: "En quelle année a été votée la loi de séparation des Églises et de l'État ?", r: "1905", cat: "histoire" },
  { q: "En 1673, quel auteur de théâtre a écrit Le Malade imaginaire ?", r: "Molière", cat: "histoire" },
  { q: "En 1997, quel chanteur britannique a chanté Candle in the Wind en hommage à Lady Diana ?", r: "Elton John", cat: "histoire" },
  { q: "Quel droit les membres permanents de l'ONU ont-ils ?", r: "Le droit de veto", cat: "histoire" },
  { q: "Quel jour férié du mois d'août célèbre l'Assomption ?", r: "Le 15 août", cat: "histoire" },
  { q: "Vrai ou faux : Milo est le nom de l'artiste qui a sculpté la Vénus de Milo ?", r: "Faux", cat: "histoire" },
  { q: "Qui a tiré le coup de feu en 1914 qui a déclenché la Première Guerre mondiale ?", r: "Gavrilo Princip", cat: "histoire" },

  // Science
  { q: "Quelle merveille naturelle est appelée le poumon du monde ?", r: "L'Amazonie", cat: "histoire" },
  { q: "En géographie, quel fleuve le plus long d'Afrique a un nom très court ?", r: "Le Nil", cat: "histoire" },
  { q: "Quelle est la boisson la plus consommée au monde après l'eau ?", r: "Le thé", cat: "science" },
  { q: "Quel artiste a peint La nuit étoilée ?", r: "Vincent van Gogh", cat: "science" },
  { q: "Où le groupe ABBA s'est-il formé ?", r: "Suède", cat: "histoire" },
  { q: "Dans la mythologie grecque, qui était le messager des dieux ? Son nom est aussi une marque de parfum.", r: "Hermès", cat: "culture" },
  { q: "Quel oiseau dont le nom commence par P peut être dressé pour porter des messages ?", r: "Un pigeon", cat: "vie" },

  // Drama — questions personnelles ajoutées par le MJ
  // Ajoute tes questions ici avec cat: "drama"
  { q: "Quel Prof est reconnu pour son absentéisme au lycée mais pas au bar ?", r: "Rochietti ou Briquet", cat: "drama" },
  { q: "Chez qui les cookies coûtent très cher ?", r: "Chris Cafet", cat: "drama" },
  { q: "Si on place Camillia et de la lave, qui est le plus chaud ?", r: "Camillia", cat: "drama" },
  { q: "Qui n'est pas raciste car il est polak ?", r: "Czurka", cat: "drama" },
  { q: "Dénys a-t-il un père ?", r: "Non", cat: "drama" },
  { q: "Qui clash Tibo Inshape dans une station service ?", r: "Jujufitcat", cat: "drama" },
  { q: "Vrai ou faux : Jérôme Viaud consomme de la cocaïne ?", r: "Vrai", cat: "drama" },
  { q: "Comment s'appelle l'influenceuse TikTok qui a créé la communauté des Bgnya ?", r: "Ophenya", cat: "drama" },
  { q: "Quel chanteur a refait surface sur le fait qu'il s'est tiré une balle dessus ?", r: "Kenji Girac", cat: "drama" },
  { q: "Quel est le plat favori de Macron ?", r: "Les cordons bleus", cat: "drama" },
  { q: "Si Eliot passe devant un tribunal, va-t-il finir en prison ?", r: "Oui", cat: "drama" },
  { q: "Clémence fait-elle des pets de foufs ?", r: "Oui", cat: "drama" },
  { q: "À quel artiste attribue-t-on la citation : Je suis ma propre muse ?", r: "Frida Kahlo", cat: "drama" },

  // Sociologie
  { q: "Qu'est-ce que le phénomène de 'bulle de filtre' sur internet ?", r: "L'algorithme qui ne montre que ce qu'on aime déjà", cat: "socio" },
  { q: "Vrai ou faux : la France est le pays qui travaille le plus d'heures par semaine en Europe ?", r: "Faux", cat: "socio" },
  { q: "Comment appelle-t-on le fait de défiler sur son téléphone sans vraiment s'en rendre compte ?", r: "Le doomscrolling", cat: "socio" },
  { q: "Vrai ou faux : les femmes gagnent en moyenne moins que les hommes à poste équivalent en France ?", r: "Vrai", cat: "socio" },
  { q: "Comment s'appelle la tendance à faire semblant d'être écolo sans l'être vraiment ?", r: "Le greenwashing", cat: "socio" },
  { q: "Quel terme désigne le fait de couper quelqu'un sans explication dans une relation ?", r: "Le ghosting", cat: "socio" },
  { q: "Vrai ou faux : les réseaux sociaux ont été conçus pour créer de l'addiction ?", r: "Vrai", cat: "socio" },
  { q: "Comment appelle-t-on la peur de manquer quelque chose qui se passe sans soi ?", r: "La FOMO (Fear Of Missing Out)", cat: "socio" },

  // Vie en général
  { q: "Vrai ou faux : on doit changer sa brosse à dents tous les 3 mois ?", r: "Vrai", cat: "vie" },
  { q: "Combien de verres d'eau faut-il boire par jour selon les recommandations ?", r: "1,5 à 2 litres", cat: "vie" },
  { q: "Vrai ou faux : regarder son téléphone avant de dormir perturbe le sommeil ?", r: "Vrai", cat: "vie" },
  { q: "Combien de fois par jour le cœur bat-il en moyenne ?", r: "Entre 60 et 100 fois par minute", cat: "vie" },
  { q: "Vrai ou faux : le café déshydrate ?", r: "Faux (légèrement diurétique mais pas déshydratant)", cat: "vie" },
  { q: "Quelle vitamine produit-on principalement grâce au soleil ?", r: "La vitamine D", cat: "vie" },
  { q: "Vrai ou faux : il faut attendre 1h après manger avant de se baigner ?", r: "Faux (mythe)", cat: "vie" },
  { q: "Combien d'heures de sommeil sont recommandées pour un adulte par nuit ?", r: "7 à 9 heures", cat: "vie" },
  { q: "Vrai ou faux : on utilise seulement 10% de notre cerveau ?", r: "Faux (mythe)", cat: "vie" },
  { q: "Quel est le premier réflexe à avoir en cas de brûlure légère ?", r: "Passer sous l'eau froide 10 minutes", cat: "vie" },
];

module.exports = { MASTER_QUESTIONS };
```

---

## Types TypeScript partagés — `packages/shared/src/types.ts`

```typescript
// ─── Spécialisations ─────────────────────────────────────────────────────────
export type Spec =
  | 'histoire'   // Histoire / Géographie
  | 'cinema'     // Cinéma / Séries
  | 'socio'      // Sociologie
  | 'drama'      // Drama (questions perso)
  | 'culture'    // Culture générale
  | 'vie';       // Vie en général

export const SPEC_LABELS: Record<Spec, string> = {
  histoire: 'Histoire / Géo',
  cinema:   'Cinéma / Séries',
  socio:    'Sociologie',
  drama:    'Drama',
  culture:  'Culture G',
  vie:      'Vie en général',
};

export const SPEC_EMOJIS: Record<Spec, string> = {
  histoire: '🗺️',
  cinema:   '🎬',
  socio:    '🧑‍🤝‍🧑',
  drama:    '🎭',
  culture:  '🧠',
  vie:      '☀️',
};

// ─── Phases du jeu ────────────────────────────────────────────────────────────
export type RoomPhase =
  | 'lobby'           // Salle d'attente + configuration
  | 'spec-pick'       // Chaque joueur choisit ses 2 spécialisations
  | 'between-rounds'  // Reconfiguration entre deux manches
  | 'playing'         // Manche en cours
  | 'vote'            // Vote pour éliminer
  | 'final'           // Duel final — premier à 5 bonnes réponses
  | 'winner-shop'     // Boutique du gagnant final
  | 'finished';       // Fin de partie

// ─── Palier de chaîne ─────────────────────────────────────────────────────────
export interface ChainTier {
  streak: number;  // Nb de bonnes réponses consécutives requis
  bonus: number;   // Points bonus ajoutés à pendingPot
}

// ─── Question ─────────────────────────────────────────────────────────────────
export interface Question {
  id: string;
  text: string;
  answer: string;  // JAMAIS envoyé aux joueurs
  points: number;
  cat: Spec;
}

export type PlayerQuestion = Omit<Question, 'answer'>;

// ─── Ingrédient ───────────────────────────────────────────────────────────────
export interface Ingredient {
  id: string;
  name: string;
  description: string;
  cost: number;
}

// ─── Joueur ───────────────────────────────────────────────────────────────────
export interface Player {
  id: string;
  name: string;
  color: string;
  specs: [Spec, Spec] | [];          // 2 spécialisations choisies
  specConfirmed: boolean;            // true quand le joueur a validé ses spés
  isConnected: boolean;
  isEliminated: boolean;
  hasVoted: boolean;
  cocktailLog: PurchasedIngredient[];
  lifetimePoints: number;            // Cumul de tous les points gagnés sur toute la partie
}

export interface PurchasedIngredient {
  ingredientId: string;
  name: string;
  description: string;
  qty: number;
  totalCost: number;
}

// ─── Étape de chaîne ──────────────────────────────────────────────────────────
export interface ChainStep {
  playerName: string;
  playerColor: string;
  questionText: string;
  questionCat: Spec;
  correct: boolean;
  bankedBefore: boolean;
  pointsEarned: number;
  tierReached: ChainTier | null;
}

export interface ShopCart {
  [ingredientId: string]: number;
}

// ─── State MJ (avec réponses) ────────────────────────────────────────────────
export interface GMRoomState {
  code: string;
  phase: RoomPhase;
  manche: number;

  players: Player[];
  eliminatedPlayers: Player[];

  // Configuration
  ingredients: Ingredient[];
  roundDuration: number;          // Secondes (défaut 120) — 0 = pas de timer
  chainMax: number;               // Longueur max de chaîne avant fin de manche (défaut 15)
  baseQuestionPoints: number;     // Points par bonne réponse (défaut 10)
  chainTiers: ChainTier[];
  eliminationsPerRound: number;   // Défaut 1

  // Manche en cours
  timerRemaining: number;
  timerRunning: boolean;
  currentPlayerIdx: number;
  currentQuestion: Question | null;        // AVEC réponse — MJ uniquement
  chainSteps: ChainStep[];

  // Chaîne collective
  currentStreak: number;
  tiersReachedThisChain: number[];
  pendingPot: number;
  securePot: number;
  bankCount: number;

  // Vote
  votes: Record<string, string>;
  tieBreak: boolean;
  tieCandidates: string[];

  // Boutique perdants (ils ne peuvent rien acheter — juste voir)
  loserQueue: Player[];
  currentLoser: Player | null;

  // Finale
  finalScores: Record<string, number>;
  finalPot: number;
  finalTarget: number;
  finalWinner: Player | null;

  // Boutique gagnant final
  winner: Player | null;
  winnerBudget: number;    // = winner.lifetimePoints (cumul toutes manches)
  winnerCart: ShopCart;
}

// ─── State Joueur (sans réponses) ────────────────────────────────────────────
export interface PlayerRoomState extends Omit<GMRoomState, 'currentQuestion'> {
  currentQuestion: PlayerQuestion | null;
}
```

---

## Mécanique des spécialisations — algorithme de sélection des questions

### Phase `spec-pick`

Après que le MJ a lancé la partie (depuis `lobby`), avant `playing` :
- Chaque joueur voit l'écran de sélection sur son téléphone
- Il choisit **exactement 2 spécialisations** parmi les 6
- Interface : 6 cartes cliquables avec emoji + label, 2 sélections max
- Bouton "Confirmer" actif uniquement quand 2 spés sont sélectionnées
- Le MJ voit en temps réel quels joueurs ont confirmé
- Quand tous ont confirmé → le MJ peut lancer la première manche

### Algorithme de tirage des questions (côté serveur)

```typescript
// Quand c'est le tour du joueur X avec specs ['cinema', 'histoire'] :

function pickNextQuestion(room: ServerRoom): Question {
  const currentPlayer = activePlayers(room.state)[room.state.currentPlayerIdx];
  const playerSpecs = currentPlayer.specs;

  // Construire un pool pondéré :
  // - Questions dans les specs du joueur : poids 1.4 (soit +40%)
  // - Questions hors specs : poids 1.0
  // - Questions déjà posées dans cette manche : exclues
  // - Même question que la précédente : exclue

  const available = room.questionPool.filter(
    q => q.id !== room.lastQuestionId && !room.askedThisRound.has(q.id)
  );

  if (available.length === 0) {
    // Toutes les questions ont été posées — réinitialiser sauf la dernière
    room.askedThisRound.clear();
    return pickNextQuestion(room); // retry
  }

  // Pondération
  const weighted: Question[] = [];
  for (const q of available) {
    const inSpec = playerSpecs.includes(q.cat as Spec);
    const weight = inSpec ? 14 : 10; // 14/10 ≈ +40%
    for (let i = 0; i < weight; i++) weighted.push(q);
  }

  const picked = weighted[Math.floor(Math.random() * weighted.length)];
  room.askedThisRound.add(picked.id);
  room.lastQuestionId = picked.id;
  return picked;
}
```

---

## Fin de manche — double condition

La manche se termine quand **l'un ou l'autre** se produit en premier :

```typescript
// Condition 1 : timer atteint 0
// → endRound() appelé par setInterval dans startTimer()

// Condition 2 : chaîne atteint chainMax
// Vérification dans handleAnswerCorrect() après streak++ :
if (room.state.currentStreak >= room.state.chainMax) {
  stopTimer(roomCode);
  endRound(roomCode, io); // → phase = 'vote'
  return;
}

// endRound() :
function endRound(roomCode: string, io: Server) {
  const room = rooms.get(roomCode);
  if (!room || room.state.phase !== 'playing') return;
  stopTimer(roomCode);
  room.state.timerRunning = false;
  room.state.phase = 'vote';
  room.state.votes = {};
  room.state.tieBreak = false;
  room.state.tieCandidates = [];
  broadcastState(room, io);
}
```

Le MJ configure `chainMax` (slider 5 → 30, défaut 15) dans le lobby et between-rounds.

---

## Points et boutique — seul le gagnant final dépense

### Accumulation des points

```typescript
// Sur chaque bonne réponse :
player.lifetimePoints += baseQuestionPoints; // Accumulé sur TOUTE la partie

// Sur chaque palier atteint :
// Les points du palier vont dans pendingPot (collectif)
// Mais NE vont PAS dans lifetimePoints (c'est le pot collectif, pas individuel)

// Sur chaque bank :
// securePot += pendingPot (collectif)
// Aucun impact sur lifetimePoints
```

### Les perdants ne peuvent rien acheter

Quand un joueur est éliminé :
- Il est marqué `isEliminated = true`
- **Pas de boutique pour lui** — on passe directement à la manche suivante
- Son `lifetimePoints` est gelé (il ne joue plus)
- La phase `shop` n'existe plus — supprimée du flow

### Le gagnant final en boutique

```typescript
// Après la finale (winner-shop) :
state.winnerBudget = state.winner.lifetimePoints; // Cumul de toutes ses bonnes réponses

// Si winnerBudget = 0 → boutique ouverte mais tout grisé
// Le MJ configure les ingrédients et leurs coûts
// Le gagnant voit son cocktail se composer en direct sur son téléphone
// Les autres voient aussi (spectateurs)
```

### Flow complet sans boutique perdants

```
lobby
  → spec-pick (tous les joueurs choisissent leurs 2 spés)
    → playing (timer OU chaîne max)
      → vote (X éliminations)
        → between-rounds (si activePlayers > 2)
          → playing ...
        → final (si activePlayers === 2)
          → winner-shop (boutique du gagnant)
            → finished
```

**Pas de phase `shop` dans ce flow — les perdants ne boivent qu'à la fin.**

---

## Serveur — `packages/server/src/roomManager.ts`

### Interface interne ServerRoom

```typescript
interface ServerRoom {
  state: GMRoomState;
  gmToken: string;
  gmSocketId: string;
  createdAt: Date;
  lastActivity: Date;
  timerInterval: NodeJS.Timeout | null;
  questionPool: Question[];      // Toutes les questions mélangées
  lastQuestionId: string | null;
  askedThisRound: Set<string>;   // IDs des questions déjà posées cette manche
}
```

### Fonctions à implémenter

**`createRoom(gmPassword, gmSocketId)`**
Génère roomCode + gmToken. Initialise le state avec les valeurs par défaut :
`roundDuration: 120`, `chainMax: 15`, `baseQuestionPoints: 10`,
`chainTiers: DEFAULT_TIERS`, `eliminationsPerRound: 1`.

**`joinRoom(roomCode, playerName, socketId)`**
Ajoute le joueur avec `specs: []`, `specConfirmed: false`, `lifetimePoints: 0`.
Attribue une couleur parmi les 8 (par ordre de connexion).
Rejette si la partie est déjà en phase `playing` ou ultérieure.

**`confirmSpecs(roomCode, playerId, specs: [Spec, Spec], io)`**
Valide exactement 2 specs. Met `player.specConfirmed = true`.
Si tous les joueurs actifs ont confirmé → émet un event `all-specs-confirmed`
pour signaler au MJ qu'il peut lancer.

**`startRound(roomCode, gmToken, io)`**
- Fisher-Yates shuffle de MASTER_QUESTIONS → `questionPool`
- Reset : `askedThisRound = new Set()`, `currentStreak = 0`,
  `pendingPot = 0`, `securePot = 0`, `bankCount = 0`,
  `tiersReachedThisChain = []`, `chainSteps = []`
- `currentQuestion = pickNextQuestion(room)`
- Lance le timer si `roundDuration > 0`
- `phase = 'playing'`

**`handleAnswerCorrect(roomCode, gmToken, io)`**
- `currentPlayer.lifetimePoints += baseQuestionPoints`
- `pendingPot += baseQuestionPoints`
- `currentStreak++`
- Vérifier paliers (chacun une seule fois via `tiersReachedThisChain`)
- Vérifier `currentStreak >= chainMax` → `endRound()` si oui
- Sinon : avancer question et joueur, émettre `chain-flash`

**`handleAnswerWrong(roomCode, gmToken, io)`**
- `pendingPot = 0`
- `currentStreak = 0`
- `tiersReachedThisChain = []`
- Avancer question et joueur
- Émettre `chain-flash { correct: false }`

**`bankPot(roomCode, playerId, io)`**
- Valider : bon joueur + `pendingPot > 0` + `phase === 'playing'`
- `securePot += pendingPot`, `pendingPot = 0`
- `currentStreak = 0`, `tiersReachedThisChain = []`
- `bankCount++`
- Émettre `bank-event`

**`endRound(roomCode, io)`**
- `stopTimer()`
- `phase = 'vote'`
- Reset votes

**`castVote / gmTiebreak / confirmElimination`**
- Même logique que v1 SAUF : après confirmation → pas de boutique
- `eliminatedPlayers.push(...losers)`, `players = players.filter(...)`
- Si `activePlayers.length === 2` → `phase = 'final'`
- Sinon si `activePlayers.length <= 1` → `phase = 'winner-shop'` direct
- Sinon → `phase = 'between-rounds'`

**`handleFinalCorrect / handleFinalWrong`**
- Même logique duel qu'avant
- `winner.lifetimePoints` s'accumule aussi pendant la finale
- Victoire → `phase = 'winner-shop'`, `winnerBudget = winner.lifetimePoints`

**`updateWinnerCart(roomCode, gmToken, ingredientId, qty, io)`**
- Valide `coût total ≤ winnerBudget`
- Met à jour `winnerCart`
- Broadcast temps réel

**`closeWinnerShop(roomCode, gmToken, io)`**
- Logue le cocktail dans `winner.cocktailLog`
- `phase = 'finished'`
- Émet `game-over`

**`startTimer / stopTimer / broadcastState / toGMState / toPlayerState`**
Même implémentation que v1. `toPlayerState()` supprime `answer`.

**`pickNextQuestion(room)`**
Algorithme de pondération décrit plus haut (+40% pour les spés du joueur actuel).

---

## Vue Maître du Jeu — `GM.tsx`

### Différences par rapport à v1

- **Phase `spec-pick`** : le MJ voit en temps réel quels joueurs ont confirmé
  leurs spés (pastilles vertes/grises). Bouton "Lancer la manche 1" actif
  seulement quand tous ont confirmé.

- **Pas d'onglet boutique** : supprimé du flow (les perdants ne boivent pas).

- **Config `chainMax`** : slider 5 → 30 dans lobby et between-rounds.
  Libellé : "Chaîne max : X réponses consécutives avant fin de manche"

- **Indicateur chaîne max** : dans l'onglet playing, afficher clairement
  `🔥 Streak : 7 / 15` (streak courant / chainMax) avec une jauge qui se remplit.

- **Phase `winner-shop`** : le MJ configure la boutique du gagnant.
  Budget = `winner.lifetimePoints` affiché en grand.
  Message : "🏆 [NOM] a gagné X pts sur toute la partie !"

### Layout responsive GM

```
Desktop  (≥1024px) : sidebar 260px fixe + zone principale onglets
Tablette (768-1023px) : sidebar 180px réduite (icônes + texte court)
Mobile   (<768px)  : topbar + zone principale + bottom nav bar fixe
```

**Topbar mobile (MJ) :**
```
[≡] LE MAILLON CUIT   BX7K2M   🔥7/15  ⚡42  🔒15   [1:32]
```
Toute l'info essentielle en une ligne, compacte.

**Bottom nav mobile (MJ) :**
```
[🎮 Jeu] [👥 Joueurs] [🗳️ Vote] [🏆 Finale]
```
Onglets contextuels selon la phase.

**Boutons d'action (playing) sur mobile :**
- Trois boutons empilés verticalement, pleine largeur, 56px hauteur min
- ✅ Bonne réponse (vert, en haut)
- ❌ Mauvaise réponse (rouge, au milieu)
- ⏭ Passer (gris, en bas)

---

## Vue Joueur — `Player.tsx`

### Phase `spec-pick`

```
┌─────────────────────────────────────┐
│  [Avatar] ALICE                     │
│                                     │
│  Choisis tes 2 spécialisations      │
│  (+40% de chances sur ces thèmes)   │
│                                     │
│  ┌──────────┐  ┌──────────┐         │
│  │ 🧠       │  │ 🎬       │         │
│  │ Culture  │  │ Cinéma   │  ✓      │
│  └──────────┘  └──────────┘         │
│  ┌──────────┐  ┌──────────┐         │
│  │ 📜       │  │ 🔬       │         │
│  │ Histoire │  │ Science  │         │
│  └──────────┘  └──────────┘         │
│  ┌──────────┐                       │
│  │ 🎭       │                       │
│  │ Drama    │  ✓                    │
│  └──────────┘                       │
│                                     │
│  [    CONFIRMER (2/2)    ]          │
└─────────────────────────────────────┘
```

- 5 cartes en grille 2 colonnes (mobile) / 3 colonnes (tablette+)
- Tap pour sélectionner/désélectionner
- Max 2 sélections — les autres se grisent quand 2 sont choisies
- Bouton confirmer actif quand exactement 2 sont sélectionnées
- Une fois confirmé : affichage "✅ Spés confirmées ! En attente des autres..."

### Phase `playing` — son tour

```
┌─────────────────────────────────────┐
│  [Avatar] ALICE   M.2    1:32 ⏱    │
│  🔥 7/15   ⚡ 42pts   🔒 15pts     │
│                                     │
│  ┌─────────────────────────────┐   │
│  │  🎬 Cinéma / Séries         │   │
│  │                             │   │
│  │  Combien y a-t-il de films  │   │
│  │  du Seigneur des anneaux ?  │   │
│  │                             │   │
│  └─────────────────────────────┘   │
│  Ta spé ! · Vaut 10 pts            │
│                                     │
│  ┌─────────────────────────────┐   │
│  │  🥃  SHOT                   │   │
│  │  Banquer 42 pts             │   │
│  └─────────────────────────────┘   │
│                                     │
│  Alice 30 │ Bob 20 │ Cam 15        │
└─────────────────────────────────────┘
```

- Badge catégorie de la question (emoji + label)
- Si la question est dans une des spés du joueur : mention "Ta spé ! 🎯"
- Timer affiché en haut à droite : `mm:ss` ou cercle SVG selon l'espace
- Jauge streak compacte `🔥 7/15`

### Phase `playing` — pas son tour

```
┌─────────────────────────────────────┐
│  [Avatar] ALICE   M.2    1:32 ⏱    │
│  🔥 7/15   ⚡ 42pts   🔒 15pts     │
│                                     │
│       Tour de [Avatar] BOB         │
│                                     │
│  ┌──────────┐ ┌──────────┐         │
│  │  Alice   │ │   Bob    │  ...    │
│  │  30 pts  │ │  20 pts  │         │
│  └──────────┘ └──────────┘         │
│                                     │
│  (En attente de ton tour...)       │
└─────────────────────────────────────┘
```

Aucune question affichée hors tour.

### Phase `vote`

Grille responsive :
- Mobile : 2 colonnes
- Tablette : 3 colonnes
- Desktop : 4 colonnes max

### Phase `winner-shop` — vue gagnant

```
┌─────────────────────────────────────┐
│  🏆 TU AS GAGNÉ !                   │
│                                     │
│  Mais personne n'échappe            │
│  au cocktail... 😈                  │
│                                     │
│  Budget : 150 pts                   │
│  (gagné sur toute la partie)        │
│                                     │
│  [animation verre qui se remplit]  │
│  Vodka 10cl ............ x2        │
│  Tabasco ............... x1        │
└─────────────────────────────────────┘
```

### Phase `winner-shop` — vue perdants (spectateurs)

```
┌─────────────────────────────────────┐
│  🏆 [NOM] A GAGNÉ !                 │
│                                     │
│  Il compose son cocktail...         │
│                                     │
│  Budget : 150 pts                   │
│  [animation verre en temps réel]   │
│  Vodka 10cl ............ x2        │
└─────────────────────────────────────┘
```

---

## Design — version retravaillée mobile first

### Principes

- **Mobile first** : tout est conçu pour le 375px d'abord
- Pas de hover-only, tout au tap
- Touch targets 48px minimum (plus confortable qu'Apple's 44px)
- Textes fluides avec `clamp()`
- Safe area iPhone avec `env(safe-area-inset-bottom)`

### Palette

```css
:root {
  /* Fonds */
  --bg:         #0A0A0C;   /* fond principal — légèrement plus sombre */
  --surface-1:  #141416;   /* cards niveau 1 */
  --surface-2:  #1E1E22;   /* cards niveau 2 (elevation) */
  --border:     #2C2C32;

  /* Couleurs sémantiques */
  --accent:     #D4F53C;   /* streak, succès — néon lime */
  --danger:     #FF4040;   /* mauvaise réponse */
  --amber:      #FFBA35;   /* SHOT, cagnotte */
  --secure:     #4AE87A;   /* banque sécurisée */
  --muted:      #64646E;
  --text:       #F0EDE8;   /* blanc cassé chaud */
  --text-dim:   #9898A6;

  /* Spécialisations */
  --spec-histoire: #FBBF24;  /* ambre — Histoire/Géo */
  --spec-cinema:   #F472B6;  /* rose  — Cinéma */
  --spec-socio:    #60A5FA;  /* bleu  — Sociologie */
  --spec-drama:    #A78BFA;  /* violet — Drama */
  --spec-culture:  #34D399;  /* vert  — Culture G */
  --spec-vie:      #FB923C;  /* orange — Vie en général */
}
```

### Typographie

- `Bebas Neue` (Google Fonts) — titres, scores, timer, code room, SHOT
- `DM Sans` (Google Fonts) — corps de texte
- Tailles fluides :
  ```css
  --text-timer:  clamp(2rem, 8vw, 4.5rem);
  --text-code:   clamp(1.8rem, 7vw, 3.5rem);
  --text-shot:   clamp(1.4rem, 5vw, 2rem);
  --text-score:  clamp(1.2rem, 4vw, 1.8rem);
  --text-q:      clamp(1rem, 3.5vw, 1.4rem);
  ```

### Couleurs d'avatar (8 fixes)

```
#FF6B6B  #FFD93D  #6BCB77  #4D96FF
#C77DFF  #FF9F43  #00D2FF  #FF6BAE
```

### Composant `SpecBadge`

Chaque spécialisation a sa couleur propre dans les cards et les badges :
```tsx
const SPEC_COLORS = {
  histoire: { bg: '#4A3010', text: '#FBBF24', border: '#D97706' },
  cinema:   { bg: '#4A1942', text: '#F472B6', border: '#DB2777' },
  socio:    { bg: '#1E3A5F', text: '#60A5FA', border: '#2563EB' },
  drama:    { bg: '#3B1F6E', text: '#A78BFA', border: '#7C3AED' },
  culture:  { bg: '#064E3B', text: '#34D399', border: '#059669' },
  vie:      { bg: '#4A2010', text: '#FB923C', border: '#EA580C' },
};
```

### Animations

```css
@keyframes flash-correct {
  0%, 100% { background: transparent; }
  30%       { background: rgba(74, 232, 122, 0.25); }
}
@keyframes flash-wrong {
  0%, 100% { background: transparent; }
  30%       { background: rgba(255, 64, 64, 0.25); }
}
@keyframes chain-break {
  0%   { transform: translateX(0); }
  20%  { transform: translateX(-10px); }
  40%  { transform: translateX(10px); }
  60%  { transform: translateX(-6px); }
  80%  { transform: translateX(6px); }
  100% { transform: translateX(0); }
}
@keyframes tier-pop {
  0%   { transform: scale(0.7) translateY(10px); opacity: 0; }
  70%  { transform: scale(1.1) translateY(-2px); opacity: 1; }
  100% { transform: scale(1) translateY(0); opacity: 1; }
}
@keyframes shot-pulse {
  0%, 100% { box-shadow: 0 0 0 0 rgba(255, 186, 53, 0.4); }
  50%       { box-shadow: 0 0 0 12px rgba(255, 186, 53, 0); }
}
@keyframes timer-pulse {
  0%, 100% { opacity: 1; }
  50%       { opacity: 0.5; }
}
@keyframes glass-fill {
  from { clip-path: inset(100% 0 0 0); }
  to   { clip-path: inset(0% 0 0 0); }
}
```

### Bouton SHOT — style mobile

```css
.shot-btn {
  width: 100%;
  min-height: 64px;
  padding: 16px 24px;
  background: var(--amber);
  color: #000;
  font-family: 'Bebas Neue', sans-serif;
  font-size: var(--text-shot);
  letter-spacing: 0.08em;
  border: none;
  border-radius: 16px;
  cursor: pointer;
  animation: shot-pulse 2s ease-in-out infinite;
  transition: transform 0.1s, opacity 0.2s;
}
.shot-btn:active  { transform: scale(0.97); }
.shot-btn:disabled {
  opacity: 0.35;
  animation: none;
  cursor: not-allowed;
}
```

### Jauge streak avec chainMax

```tsx
// ChainMeter affiche "🔥 7 / 15" avec une barre
// Segments colorés selon les paliers atteints
// Marqueur rouge à la position chainMax
// Quand streak >= 80% de chainMax → barre clignote

<div className="streak-bar">
  <div className="streak-fill" style={{ width: `${(streak / chainMax) * 100}%` }} />
  {tiers.map(tier => (
    <div key={tier.streak}
      className="tier-marker"
      style={{ left: `${(tier.streak / chainMax) * 100}%` }}
    />
  ))}
</div>
```

### Cards spécialisation (SpecPicker)

```tsx
// Mobile : grille 2 colonnes, cards carrées 140px
// Tablette : grille 3 colonnes
// Desktop : grille 5 colonnes (toutes en ligne)

<div className="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-3">
  {SPECS.map(spec => (
    <button
      key={spec}
      onClick={() => toggleSpec(spec)}
      className={`spec-card ${selected.includes(spec) ? 'selected' : ''}
                  ${selected.length === 2 && !selected.includes(spec) ? 'disabled' : ''}`}
      style={{ '--spec-color': SPEC_COLORS[spec].text }}
    >
      <span className="text-3xl">{SPEC_EMOJIS[spec]}</span>
      <span>{SPEC_LABELS[spec]}</span>
      {selected.includes(spec) && <span className="check">✓</span>}
    </button>
  ))}
</div>
```

---

## Événements Socket.io supplémentaires

### Nouveaux par rapport à v1

```typescript
// Client → Serveur
'confirm-specs'     ({ roomCode, playerId, specs: [Spec, Spec] })
'set-chain-max'     ({ roomCode, gmToken, chainMax: number })

// Serveur → Client
'specs-updated'     (players: Player[])          // Quand un joueur confirme ses spés
'chain-max-reached' ({ streak: number })          // Animation spéciale quand chaîne = max
'all-specs-confirmed' ()                          // Tous les joueurs ont confirmé
```

### Supprimés par rapport à v1

```typescript
// Plus de boutique perdants → supprimer :
'confirm-elimination'   // remplacé : l'élimination est directe après vote
'update-cart'           // supprimé
'close-shop'            // supprimé
```

---

## Raccourcis clavier MJ

```
Enter / →        Bonne réponse
← / Backspace    Mauvaise réponse
Space            Passer
T                Terminer la manche (confirmation)
C                Confirmer l'élimination (phase vote)
```

---

## Configuration serveur — valeurs par défaut

```typescript
const DEFAULTS = {
  roundDuration:       120,   // secondes
  chainMax:            15,    // bonnes réponses consécutives
  baseQuestionPoints:  10,    // pts par bonne réponse
  chainTiers: [
    { streak: 3,  bonus: 5  },
    { streak: 9,  bonus: 9  },
    { streak: 14, bonus: 15 },
  ],
  eliminationsPerRound: 1,
  finalTarget:          5,    // bonnes réponses pour gagner la finale
};
```

---

## Générateur de codes de room

```typescript
// Évite O/0, I/1, U/V — lisible à voix haute
const CHARS = 'ABCDEFGHJKLMNPQRSTWXYZ23456789';

export function generateRoomCode(): string {
  return Array.from({ length: 6 }, () =>
    CHARS[Math.floor(Math.random() * CHARS.length)]
  ).join('');
}

export function generateGmToken(): string {
  return 'gm-' + crypto.randomUUID().slice(0, 8);
}

export const AVATAR_COLORS = [
  '#FF6B6B', '#FFD93D', '#6BCB77', '#4D96FF',
  '#C77DFF', '#FF9F43', '#00D2FF', '#FF6BAE',
];
```

---

## Règles critiques à ne jamais oublier

1. **Timer côté serveur uniquement** — setInterval dans roomManager, clients affichent `timerRemaining` reçu via `timer-tick`.

2. **Double fin de manche** — `endRound()` appelé si timer = 0 OU si `currentStreak >= chainMax`. Vérification après chaque bonne réponse.

3. **Deux sérialisations** — `toGMState()` avec `answer`, `toPlayerState()` sans. Broadcast différencié via `gmSocketId`.

4. **SHOT côté joueur** — `bank-pot` vient du joueur. Validation serveur : bon tour + pendingPot > 0 + phase playing.

5. **Question cachée hors tour** — `WaitingView` et `WaitingFinalView` ne rendent jamais `currentQuestion`.

6. **Algorithme spés** — Poids 14 si question dans les spés du joueur, poids 10 sinon. Tirage aléatoire dans le pool pondéré.

7. **Pas de boutique pour les perdants** — La phase `shop` n'existe pas. Après vote + élimination : `between-rounds` ou `final` directement.

8. **`lifetimePoints`** — Accumulé sur le joueur à chaque bonne réponse individuelle. Le `pendingPot`/`securePot` est séparé (collectif). `winnerBudget = winner.lifetimePoints`.

9. **Phase `spec-pick`** — Obligatoire avant la première manche. Le MJ ne peut pas lancer tant que tous n'ont pas confirmé leurs 2 spés.

10. **`paliers une seule fois`** — `tiersReachedThisChain` empêche le re-déclenchement dans la même chaîne.

11. **`securePot` intouchable** — seul `pendingPot` tombe à 0 sur mauvaise réponse.

12. **`chain-max-reached`** — Émettre cet event spécial avant `endRound()` pour déclencher une animation distincte ("⛓️ CHAÎNE MAXIMALE !") sur tous les appareils.

13. **Finale → winner-shop** — `winner.lifetimePoints` s'accumule aussi pendant les bonnes réponses de la finale.

14. **`finished` seulement après `close-winner-shop`**.

---

## Checklist Codex

- [ ] Monorepo npm workspaces fonctionnel
- [ ] `questions.js` avec champ `cat` sur chaque question
- [ ] Types TypeScript complets incluant `Spec`, `specConfirmed`, `lifetimePoints`
- [ ] Phase `spec-pick` avec `SpecPicker.tsx` (grille responsive, 2 sélections max)
- [ ] Algorithme de pondération des questions (+40% pour les spés du joueur)
- [ ] Badge catégorie sur la question + mention "Ta spé ! 🎯"
- [ ] Double fin de manche : timer OU chainMax
- [ ] Jauge streak avec marqueur chainMax + animation chaîne maximale
- [ ] Configurer `chainMax` dans lobby et between-rounds
- [ ] Pas de phase `shop` pour les perdants
- [ ] `lifetimePoints` accumulé sur toute la partie
- [ ] Phase `winner-shop` : `winnerBudget = winner.lifetimePoints`
- [ ] Vue gagnant vs vue spectateurs en `winner-shop`
- [ ] Timer côté serveur
- [ ] Broadcast différencié MJ/joueurs (réponses jamais envoyées aux joueurs)
- [ ] SHOT côté joueur uniquement, validé serveur
- [ ] Questions jamais affichées hors tour
- [ ] Finale duel alternance stricte, premier à 5
- [ ] Raccourcis clavier MJ
- [ ] Design mobile first — topbar + bottom nav sur mobile MJ
- [ ] `SpecBadge` avec couleurs par catégorie
- [ ] Animations : flash réponse, SHOT, palier, chaîne brisée, chaîne max
- [ ] Touch targets 48px minimum
- [ ] `clamp()` sur tous les textes importants
- [ ] Safe area iPhone
- [ ] QR code fonctionnel
- [ ] Reconnexion gérée (sessionStorage)
- [ ] Expiration rooms après 4h, max 50 rooms
- [ ] README avec `npm install && npm run dev`
