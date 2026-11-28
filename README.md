# kazxdig

Extraction de place Roblox côté client : le script reconstruit l'arbre d'instances de la place en mémoire puis
réécrit un fichier de format Roblox (`.rbxlx` pour une place, `.rbxmx` pour un modèle), ouvrable directement
dans Roblox Studio.

**Les extractions vont dans `C:\rblx\<nom du jeu>.rbxlx`.**

> Projet indépendant, non affilié à Roblox Corporation. Licence et mention de crédit obligatoires :
> voir `LICENSE` et la section 7.

---

## 1. Sortie des fichiers

| Cas | Chemin produit |
| --- | --- |
| Extraction de place (défaut) | `C:\rblx\<nom du jeu>.rbxlx` — ex. `C:\rblx\Jailbreak.rbxlx` |
| Modèle (`Object = ...`) | `C:\rblx\<nom de l'instance>_<PlaceId>_<debugId>.rbxmx` |
| `FilePath = "mon_export"` | `C:\rblx\mon_export.rbxlx` (l'extension est ajoutée si absente) |
| `OutputFolder = "D:\\extractions"` | `D:\extractions\<nom du jeu>.rbxlx` |
| `OutputFolder = ""` | dossier `workspace/` de l'exécuteur (comportement d'origine) |

Détails :

- Le dossier `C:\rblx` est **créé automatiquement** (`makefolder`) s'il n'existe pas.
- Le nom du fichier vient de `game.Name`, nettoyé des caractères interdits par Windows (`\ / : * ? " < > |`).
- Si l'exécuteur refuse les chemins absolus (sandbox du `workspace/`), le script **prévient** dans la console
  et écrit dans `workspace/rblx/<nom du jeu>.rbxlx` à la place — l'extraction n'est jamais perdue.
- Créer un dossier à la racine de `C:\` peut demander les droits administrateur : si l'écriture échoue,
  crée `C:\rblx` une fois à la main (Explorateur → « Nouveau dossier ») puis relance le script.

---

## 2. Lancement

Prérequis : un exécuteur **UNC** avec `decompile` (ou `request` + `getscriptbytecode`), `gethiddenproperty`,
`getnilinstances`, `writefile`, `makefolder`, `loadstring`, `game:HttpGet`.

**a) Après avoir collé le script dans l'exécuteur** — exécute-le : un menu `kazxdig` s'affiche au centre de
l'écran (déplaçable via sa barre de titre, fermeture par la croix). Clique sur **LAUNCH** pour lancer
l'extraction avec les options par défaut ; le bouton affiche `RUNNING...` pendant la sauvegarde puis
repasse à `LAUNCH`, et le libellé sous le titre indique le résultat (ou l'erreur).

**b) Depuis un fichier local** (le script est dans le `workspace/` de l'exécuteur) :

```lua
local extract = assert(loadstring(readfile("saveinstance.luau"), "saveinstance"))()
extract({})                       -- place complète, scripts décompilés, sortie C:\rblx\<jeu>.rbxlx
extract({ mode = "full" })        -- tout sauver (y compris ReplicatedStorage, Lighting…)
extract({ Decompile = false })    -- sans décompilation, beaucoup plus rapide
extract({ Object = game.Workspace.Map })   -- un modèle -> C:\rblx\Map_....rbxmx
```

Le chargement du fichier affiche aussi le menu `kazxdig` (il suffit alors de cliquer sur `LAUNCH`) ;
les appels ci-dessus restent valables pour passer des options précises.

**c) Depuis le dépôt GitHub** — dépôt **privé** : le lien `raw` ne fonctionne que pour toi (token requis). Pour partager, utilise un Gist public ou le fichier local de la variante b) :

```lua
local url = "https://raw.githubusercontent.com/kazxjdc-glitch/kk/main/saveinstance.luau"
loadstring(game:HttpGet(url, true), "saveinstance")({})
```

Un compteur en haut à droite affiche la progression. À la fin :
`Saved! Time 12.4 seconds; Size 38.2 MB` (ou `Failed! Check F9 console` en cas d'erreur).

---

## 3. Options utiles

| Option | Défaut | Effet |
| --- | --- | --- |
| `OutputFolder` | `"C:\\rblx"` | Dossier de sortie des exports. |
| `FilePath` | `false` | Nom du fichier (sans extension). |
| `mode` | `"optimized"` | `optimized` (léger), `full` (tout), `scripts` (branches avec scripts), autre = seulement `ExtraInstances`. |
| `ExtraInstances` | `{}` | Instances ajoutées à la sauvegarde. |
| `Object` | `false` | Exporte une instance en `.rbxmx` (`Object = game` → `.rbxlx`). |
| `Decompile` / `noscripts` | `true` / `false` | Décompilation des scripts via l'exécuteur. |
| `DecompileIgnore` | `{Chat, TextChatService}` | Scripts laissés en `-- Ignored`. |
| `timeout` | `10` | Secondes max par script. |
| `IgnoreDefaultProperties` | `true` | N'écrit pas les propriétés à leur valeur par défaut. |
| `IgnoreList` | `{CoreGui, CorePackages}` | Exclusions (instance, classe, ou classe + nom). |
| `NilInstances` | `false` | Ajoute les instances orphelines sous `Nil Instances`. |
| `SaveNonCreatable` | `false` | Sauve les instances non créables en `Folder`. |
| `ShowStatus` | `true` | Affiche la progression dans le jeu. |
| `ReadMe` | `true` | Ajoute un `Script` « README » contenant les options utilisées. |
| `SaveCacheInterval` | `0x1600` | Fréquence d'écriture sur disque (octets). |

Liste complète, modes, options risquées (`AllowResettingProperties`, `SharedStringOverwrite`) et
fonctionnement interne détaillé : voir le guide complet à la racine du dossier de travail (`README.md`).

---

## 4. Importer dans Studio

1. Ouvrir le `.rbxlx` (place) ou glisser le `.rbxmx` (modèle) dans une place ouverte.
2. **Sauvegarder immédiatement** en `.rbxl` (binaire) : cela fige les valeurs des propriétés.
3. Corrections courantes :
   - pas de spawn → déplacer les scripts de `StarterPlayer` ;
   - chat cassé → `game:GetService("Chat"):ClearAllChildren()` ;
   - collisions unions/MeshPart → `CollisionFidelity = Default` sur les `TriangleMeshPart` ;
   - caméra figée → `workspace.CurrentCamera.CameraType = Enum.CameraType.Fixed`.

---

## 5. Mettre ce dossier sur GitHub

Le dépôt git est déjà initialisé dans ce dossier (`.git`, `.gitattributes`). Depuis ce dossier :

```bash
git add -A
git commit -m "kazx-dig: export des places vers C:\\rblx"
git branch -M main
git remote add origin https://github.com/kazxjdc-glitch/kk.git   # ou : git remote set-url origin ...
git push -u origin main
```

Dépôt : <https://github.com/kazxjdc-glitch/kk> — communauté : <https://discord.gg/akilaleaks>

Le `.gitignore` exclut déjà les extractions (`*.rbxlx`, `*.rbxmx`, `rblx/`) et les caches, pour ne jamais
committer de contenu de jeu.

---

## 6. Limites

- Sortie **XML uniquement** (pas de `.rbxl` binaire) : resauver dans Studio.
- Dépend de l'exécuteur : sans `decompile`, les scripts sortent en commentaire d'erreur.
- Les chemins absolus peuvent être bloqués par certains exécuteurs → repli automatique sur `workspace/rblx/`.
- Pas de reprise après crash : un fichier interrompu est invalide (il manque `</roblox>`).

---

## 7. Licence

- Le fichier `LICENSE` doit rester joint au projet et accompagner toute redistribution.
- Mention de crédit à conserver telle quelle, exigée par la licence :
  `UniversalSynSaveInstance https://discord.gg/wx4ThpAsmw`.
- Le code d'origine ne doit pas être présenté comme écrit par toi.
- Formats de fichiers : spécifications publiques de Roblox (`RobloxAPI/spec`) et `rbx-dom`.
- Communauté et support : <https://discord.gg/akilaleaks>.
- Usage prévu : développement, debug, archivage et recherche. Vous êtes responsable du respect des
  conditions d'utilisation de Roblox.

---

## 8. Arborescence (tout le matériel du projet)

| Chemin | Contenu |
| --- | --- |
| `saveinstance.luau` | **Script principal patché** : point d'entrée, sortie `C:\rblx\<nom du jeu>.rbxlx`. |
| `Tools/saveinstance_indented.luau` | Le même code, version indentée lisible : c'est **ici** qu'on modifie la logique de l'extraction. |
| `Tools/` (probes) | Outils Python/Luau qui produisent les listes de types, classes non créables, classes sans héritage… (`Data`). |
| `Tools/Run Probes.py` | Relance tous les probes Python du dossier. |
| `TODO/PropertyPatches.luau` | Notes de travail sur les patchs de propriétés XML. |
| `moonwave.toml`, `.moonwave/` | Config du site de documentation (Moonwave) et logo. |
| `README.md`, `LICENSE` | Ce guide et la licence (mention de crédit obligatoire). |

### Boucle de travail pour un rework

1. Modifier `Tools/saveinstance_indented.luau` (seul fichier de logique, ≈1 900 lignes).
2. Resynchroniser le point d'entrée :

```bash
cp Tools/saveinstance_indented.luau saveinstance.luau
sed -i 's/^synsaveinstance({ __DEBUG_MODE = true }).*$/return synsaveinstance/' saveinstance.luau
```

3. Tester dans l'exécuteur : `loadstring(readfile("saveinstance.luau"))()({})`.

Repères dans le fichier : `OPTIONS` (≈ ligne 803), `OutputFolder`/helpers de chemin (≈ ligne 1000),
calcul de `placename` (≈ 1100), `savehierarchy` (écriture XML), `savegame` (sections finales et `README`),
`synsaveinstance` (fin de fichier).
