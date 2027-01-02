---
title: Fermions duaux (OpenDF)
linkTitle: OpenDF
description: "Self-énergies et susceptibilités dépendantes de l'impulsion du modèle de Hubbard par la méthode des fermions duaux, à partir d'un seul fichier de paramètres, avec opendf_run."
math: true
weight: 30
---

La méthode des fermions duaux ajoute une dépendance en impulsion à une solution DMFT à un site du modèle de Hubbard. La DMFT donne une self-énergie $\Sigma(i\omega_n)$ identique pour toutes les impulsions. Le programme ALPS `opendf` part d'une solution DMFT et calcule $\Sigma(\mathbf k, i\omega_n)$, $G(\mathbf k, i\omega_n)$ ainsi que les susceptibilités de spin et de charge $\chi(\mathbf q, i\Omega_m)$.

Ce que la DMFT néglige est décrit par de nouveaux fermions, dits « duaux ». Ils interagissent par l'intermédiaire du **vertex** : l'interaction effective de deux électrons sur l'impureté de la DMFT, calculée à partir de la fonction de Green à deux particules de cette impureté. `opendf` utilise l'approximation des diagrammes en échelle (*ladder*) : elle inclut la diffusion répétée de deux particules, par laquelle se forment les fluctuations de spin et de charge, et néglige les processus plus complexes.

**`opendf_run` est un script fourni avec ALPS, qui lance pour vous les programmes d'ALPS** à partir d'un seul fichier de paramètres, en trois étapes :

1. Le programme `dca`, avec le solveur `ctaux`, fait converger la DMFT (répertoire `dmft/`).
2. Les mêmes programmes effectuent une itération plus longue, qui mesure la fonction de Green à deux particules (`vertex/`).
3. `opendf_run` lance ensuite le code `opendf` d'ALPS sur ce résultat (`df/`).

Le script lui-même ne contient aucune physique. Il transmet les fichiers et les paramètres d'un programme au suivant, et les conserve dans les trois répertoires.

**Utilisez les fermions duaux lorsque**

- vous cherchez des corrélations spatiales au-delà de la DMFT, de portée supérieure à celle que peut décrire un amas [DCA](/documentation/methods/dmft/dca) ;
- vous avez besoin de fonctions lisses de l'impulsion, là où la DCA donne une seule valeur par secteur de la zone de Brillouin ;
- la DMFT est un point de départ raisonnable.

**Ne les utilisez pas lorsque**

- le système est ordonné : seule la phase paramagnétique est traitée ;
- le système est proche d'une transition vers une phase ordonnée : si les fluctuations sont très fortes, la méthode n'est plus valable, et `opendf` [refuse](#peut-on-se-fier-au-résultat) le résultat ;
- vous avez besoin d'une [erreur contrôlée](#limites-connues-et-précision).

{{< callout type="info" >}}
Ces programmes ne figurent ni dans ALPS 3.1.0 ni dans le paquet `pyalps`. [Compilez la branche `master` à partir des sources](/start/source), avec les bibliothèques Eigen, FFTW et NFFT et l'option CMake `-DALPS_ENABLE_NFFT=ON`. Les calculs parallèles nécessitent `-DALPS_ENABLE_MPI=ON`.
{{< /callout >}}

## Lancer un calcul

Écrivez un fichier de paramètres `params.ini` dans un répertoire vide. Seules les trois premières lignes sont obligatoires :

```ini
lattice = square
U = 2
BETA = 3

MAX_TIME = 20
processes = 4
```

Les autres limitent ce premier essai à environ neuf minutes sur quatre cœurs. Lancez le calcul avec

```ShellSession
opendf_run params.ini
```

Le script affiche :

```text
square lattice, U = 2, t = 1, BETA = 3, MU = 0

DMFT: 10 iterations of 20 s on each of 4 processes, in dmft/
  iteration   Im Sigma(iw0)   change of the bath        sweeps
          1        -0.10109                           ~1019760
          2        -0.10418              0.01863      ~1041488
          3        -0.10201              0.00049      ~1029696
        ...
          9        -0.10293              0.00020      ~1073760
         10        -0.10365              0.00015      ~1017136
  Settled: in each of the last two iterations the bath (1/G0 at the ten lowest frequencies)
  changed by less than 0.02 t, and Sigma(iw0) by less than 5 % or 0.005 t.

Four-point measurement: one iteration of 240 s (12 x MAX_TIME) on each of 4 processes from the last bath, in vertex/
  done in 240 s, ~309744 sweeps

OpenDF: runs the ALPS code opendf, in df/
  done in 102 s

  Dual fermion iterations: converged after 11, residual 6.46973e-08
  Ladder: converges, largest leading eigenvalue 0.362321
  Bosonic frequencies in the self-energy: 9 of the 9 non-negative ones of the vertex
  Self-energy at the lowest Matsubara frequency, mu = 0:
    k = (0.500 pi, 0.500 pi): Re 0, Im -0.105853
    k = (1.000 pi, 0.000 pi): Re 0, Im -0.119621
  Largest static susceptibility, with the lattice bubble:
    spin_susc_full 0.452879 at q = (1.000 pi, 1.000 pi)
    charge_susc_full 0.187865 at q = (1.000 pi, 1.000 pi)
    (the susceptibility of n_up - n_dn is 4 times that of spin)
```

Vérifiez quatre points :

- **`Settled`** : le bain et $\Sigma$ ont peu changé au cours des deux dernières itérations. Près de la transition de Mott, ou avec des itérations très courtes, cela peut arriver par hasard ; regardez donc aussi le tableau : les dernières valeurs ne doivent ni dériver ni trop fluctuer.
- **`Dual fermion iterations: converged`**.
- **`Ladder: converges`** : la somme des contributions de la diffusion répétée est finie. C'est indispensable, sinon les valeurs n'ont pas de sens. La valeur propre indiquée sur cette ligne doit être inférieure à 1.
- Aucune ligne ne contient `Warning`. Seul un avertissement sur la série en échelle dans une des premières itérations [peut être sans conséquence](#peut-on-se-fier-au-résultat).

Le résultat se trouve dans `df/df.h5`. Le tutoriel [DMFT-10](../../../../tutorials/dmft/dmft10) présente un exemple complet avec des figures.

## Paramètres

`opendf_run --help` affiche tous les paramètres. Voici ceux que l'on modifie habituellement :

| **Nom** | **Valeur par défaut** | **Description** |
| :------- | :---------- | :-------------- |
| lattice | obligatoire | `square`, `square_nnn` (avec $t'$ sur les deux diagonales) ou `cubic1d`. |
| U | obligatoire | Interaction locale (sur un même site). |
| BETA | obligatoire | Température inverse. |
| MU | 0 | Potentiel chimique. 0 correspond au demi-remplissage si $t'=0$. |
| t, tprime | 1, aucun | Amplitude de saut $t$ entre premiers voisins, et $t'$ pour `square_nnn`, avec la convention de signe de [`dca`](/documentation/methods/dmft/dca#the-dca-program). |
| kpts | 32 | Nombre d'impulsions dans chaque direction, voir [plus bas](#fréquences-et-impulsions). |
| MAX_IT | 10 | Nombre d'itérations DMFT. |
| MAX_TIME | 300 | Durée d'une itération DMFT, en secondes. |
| SWEEPS | aucun | Nombre de balayages Monte-Carlo de chaque processus MPI par itération DMFT, voir [plus bas](#temps-et-balayages). |
| vertex_factor | 12 | Durée de l'étape 2, la mesure pour le vertex, en unités d'une itération DMFT. |
| NOMEGA4 | 64 | Nombre de fréquences fermioniques positives du vertex, voir [plus bas](#fréquences-et-impulsions). |
| NOMEGA4_BOSE | 8 | Nombre de fréquences bosoniques positives du vertex. |
| df_sc_mix | 0.5 | Coefficient de mélange au début des itérations des fermions duaux : part de la nouvelle fonction de Green dans chaque itération, supérieure à 0 et au plus égale à 1. |
| update_df_mixing | true | `opendf` réduit de lui-même ce coefficient si les itérations deviennent cycliques. `false` le maintient constant. |
| SEED | 1 | Graine du générateur de nombres aléatoires. |
| processes | 1 | Nombre de processus MPI : transmis à `mpirun -n` pour `ctaux`, et pour la boucle DF d'`opendf`. Nécessite ALPS compilé avec MPI. |

Les paramètres qui portent le même nom dans les programmes `dmft`, `dca` et `ctaux` ont le même sens, et les formes avec préfixe `sc.MAX_IT`, `ctaux.SWEEPS`, `ctaux.NOMEGA4`, `ctaux.NOMEGA4_BOSE` et `dca.L` (= `kpts`) sont également acceptées. Utilisé seul, `opendf` appelle $t'$ `tp`.

Avec les valeurs par défaut, un calcul dure presque deux heures. Lancé avec `nohup opendf_run params.ini &`, il se poursuit après votre déconnexion.

- **Un `MAX_IT` plus grand** est nécessaire si les valeurs du tableau DMFT dérivent encore dans un sens, **un `MAX_TIME` plus long** si elles fluctuent.
- **Un `vertex_factor` plus grand** est nécessaire si les résultats des fermions duaux changent visiblement avec `SEED`. À basse température, il faut plus de fréquences, et chaque balayage prend alors plus de temps. Pour ne refaire que les étapes 2 et 3, renommez `vertex` et `df` puis relancez, par exemple avec `opendf_run params.ini --vertex_factor=30`.
- **Une densité fixée** au lieu de `MU` : choisissez `sc.ADJUST_MU = true` et donnez une valeur à `sc.TARGET_DENSITY`, par exemple `0.9`. La boucle demande alors plus d'itérations. Le résumé final indique la valeur de $\mu$ obtenue.
- **D'autres paramètres** de `dca`, `ctaux` et `opendf` peuvent aussi être donnés, par exemple `df_sc_iter`, le nombre maximal d'itérations des fermions duaux. `opendf_run` fixe `ctaux.FOURPOINT_BINNING = false`, ce qui accélère l'étape 2 ; les barres d'erreur de la fonction de Green à deux particules ne sont alors pas fiables. `opendf` ne les utilise pas. Choisissez `true` si vous en avez besoin.
- **Mélange** : définissez `df_sc_mix` dans `params.ini` ou sur la ligne de commande. À basse température, les itérations des fermions duaux peuvent devenir cycliques, ou passer par une série en échelle divergente, avant de converger. `opendf` réduit alors de lui-même le coefficient de mélange. Si la convergence reste lente, essayez `df_sc_mix = 0.2`. À haute température, `df_sc_mix = 1` est plus rapide et donne le même résultat. Pour ne refaire que cette étape, renommez `df` et lancez `opendf_run params.ini --stage=df --df_sc_mix=0.2`.

Tout paramètre peut être remplacé sur la ligne de commande, par exemple `opendf_run params.ini --U=3`.

### Temps et balayages

On fixe normalement le temps, `MAX_TIME` ; avec plus de processus, on effectue alors plus de balayages. Si `SWEEPS` est aussi donné, une itération s'arrête à la première limite atteinte. Avec `SWEEPS` seul, sans `MAX_TIME` dans le fichier, les résultats sont reproductibles ; avec une limite de temps, ils varient d'un calcul à l'autre dans les limites des erreurs statistiques. Pour l'étape 2, `vertex_factor` multiplie les deux limites ; `vertex_time` et `vertex_sweeps` les fixent directement.

La sortie indique le nombre de balayages effectués par l'ensemble des processus (`~` : une estimation). Le nombre de balayages par seconde dépend de `BETA` et de `U`. À $U/t=2$ et `BETA = 3`, un cœur (Ryzen 7 5800X) effectue environ 12 700 balayages par seconde à l'étape 1. À l'étape 2, il en effectue de 9 000 à 10 000 avec `NOMEGA4 = 10` et `NOMEGA4_BOSE = 4`, mais seulement 340 environ avec les valeurs par défaut 64 et 8 : **un balayage y prend environ 35 fois plus de temps qu'à l'étape 1, et c'est pourquoi l'étape 2 a besoin de la durée plus longue fixée par `vertex_factor`.**

### Fréquences et impulsions

| Grille | Valeur par défaut | Domaine couvert, à `BETA = 3` | à `BETA = 10` |
| :--- | :------ | :-------------------- | :------------- |
| `NOMEGA4 = 64` | 128 fréquences fermioniques, $n=-64\ldots63$ | $\lvert\omega_n\rvert \le 133\,t$ | $40\,t$ |
| `NOMEGA4_BOSE = 8` | 17 fréquences bosoniques, $m=-8\ldots8$ | $\lvert\Omega_m\rvert \le 17\,t$ | $5\,t$ |
| `kpts = 32` | $32\times32$ impulsions, pour la DMFT comme pour `opendf` | | |

- **À basse température, il faut plus de fréquences**, car le domaine d'énergie couvert par un nombre fixe de fréquences diminue avec la température. `NOMEGA4_BOSE` agit surtout sur $\mathrm{Re}\,\Sigma$.
- **Coût** : si l'on double `NOMEGA4`, l'étape 2 dure environ 4 fois plus longtemps pour le même nombre de balayages, et `opendf` a duré 6.5 fois plus longtemps lors d'un test. Passer `NOMEGA4_BOSE` de 3 à 8 double presque la durée de l'étape 2.
- **Augmentez `kpts`** près de l'ordre magnétique et à basse température : prenez au moins $5\,\beta t$ sur le réseau carré et $8\,\beta t$ pour la chaîne. En dessous, `dca` et `opendf`, qui effectuent la somme sur $\mathbf k$ de manières différentes, peuvent donner des résultats différents, et `opendf_run` propose une valeur plus grande. `kpts` doit être pair ; avec un multiple de 4, le point $(\pi/2,\pi/2)$ appartient à la grille. À $U/t=2$, $\beta t=14$ et à demi-remplissage, $\mathrm{Im}\,\Sigma(i\omega_0)$ en $(\pi/2,\pi/2)$ vaut $-0.061\,t$ avec `kpts = 32` et $-0.052\,t$ avec 80. Une grille trop grossière peut même donner à une self-énergie métallique l'apparence de celle d'un isolant.
- `N` et `NMATSUBARA`, les grilles de la DMFT, sont déterminés à partir de `BETA`, `U` et `t`.

## Étapes, reprises et calcul sur cluster

**Une étape à la fois.** `--stage=dmft`, `--stage=vertex` et `--stage=df` n'exécutent respectivement que l'étape 1, 2 ou 3. Les résultats sont dans le répertoire du même nom. `--dry-run` montre ce qui serait fait.

**Après un arrêt**, relancez la même commande. Les étapes et les itérations DMFT terminées sont conservées ; celle qui a été interrompue recommence du début, car le solveur n'enregistre ses résultats qu'à la fin.

**Utilisez un nouveau répertoire pour chaque jeu de paramètres.** Si un répertoire contient des résultats obtenus avec d'autres paramètres, `opendf_run` s'arrête et indique la différence. Pour ne refaire que les dernières étapes, renommez leurs répertoires. Les commandes suivantes relancent `opendf` avec les seules fluctuations statiques :

```ShellSession
mv df df_all
opendf_run params.ini --stage=df --nbosonic=1
```

De même, renommez `vertex` et `df` pour poursuivre la boucle DMFT avec un `MAX_IT` plus grand.

### Sur un cluster

ALPS doit être compilé avec MPI. Lancez `opendf_run` une seule fois, sans `mpirun` ni `srun` ; il démarre lui-même les programmes parallèles :

```ShellSession
opendf_run params.ini --processes="$SLURM_NTASKS" --launcher=srun
```

Le script Slurm <a class="alps-download" href="https://raw.githubusercontent.com/ALPSim/ALPS/master/tutorials/dmft-10-opendf/job.sh" data-filename="job.sh" target="_blank" rel="noopener">`job.sh`</a> exécute tout dans un seul job, ou lance un job par étape. Il a été testé avec un programme remplaçant `srun`, pas encore sous Slurm. Le temps alloué au job doit être supérieur à (`MAX_IT` + `vertex_factor`) × `MAX_TIME`.

**Comment `opendf` utilise les processus.** Il répartit les couples formés d'une fréquence bosonique et d'une impulsion $\mathbf q$, les impulsions reliées par symétrie ne comptant qu'une fois : 153 pour $32\times32$ sur le réseau carré. Vous pouvez donc utiliser plus de processus qu'il n'y a de fréquences bosoniques, et un `NOMEGA4_BOSE` plus grand donne plus de travail qui se répartit bien. Le démarrage et l'accès aux fichiers ne sont pas répartis, et chaque processus garde toutes les données en mémoire. Avec $64\times64$ impulsions, `NOMEGA4 = 32` et `NOMEGA4_BOSE = 4`, `opendf` a pris 63 s sur un cœur, 17 s sur quatre et 9.2 s sur huit (mesuré avec `df_sc_mix = 1` ; la valeur par défaut 0.5 demande plus d'itérations à cette température).

## Résultats

Tout se trouve dans le groupe `/df` de `df/df.h5`. L'essentiel est :

| **Chemin** | **Contenu** |
| :------- | :---------- |
| `status/` | ce qui est valide, voir [plus bas](#peut-on-se-fier-au-résultat) |
| `sigma_lat`, `glat` | $\Sigma(\mathbf k, i\omega_n)$ et $G(\mathbf k, i\omega_n)$ |
| `sigma_dmft` | $\Sigma(i\omega_n)$ de la DMFT |
| `spin_susc_full_W<Ω>_k`, `charge_susc_full_W<Ω>_k` | susceptibilités en fonction de $\mathbf q$ ; les susceptibilités statiques portent `W0.000000` |
| `spin_eigenvalue_W<Ω>_k`, `charge_eigenvalue_W<Ω>_k` | proximité d'un ordre de vecteur d'onde $\mathbf q$ ; 1 correspond à une instabilité |

Le [README](https://github.com/ALPSim/ALPS/blob/master/src/apps/dmft/opendf/README.md#output) donne la liste des autres. N'utilisez pas `spin_susc` et `charge_susc` sans `full` : ce n'est qu'une partie des susceptibilités, qui peut être négative.

Chaque fonction comporte `data`, avec les parties réelle et imaginaire dans la dernière dimension, et `grids/<i>/values`, les fréquences ou les impulsions de la dimension `i`. Les impulsions vont de 0 à $2\pi$ :

```python
import h5py

with h5py.File("df/df.h5", "r") as f:
    status = {name: value[()] for name, value in f["df/status"].items()}
    sigma = f["df/sigma_lat/data"][()]  # (frequency, kx, ky, re/im)
    chi = f["df/spin_susc_full_W0.000000_k/data"][()]  # (qx, qy, re/im)

assert status["converged"] and status["ladder_valid"] and status["susc_valid"]
w0 = sigma.shape[0] // 2    # the first positive frequency
pi = sigma.shape[1] // 2    # the index of k = pi
print("Im Sigma at (pi, 0):", sigma[w0, pi, 0, 1])
print("spin susceptibility of n_up - n_dn at (pi, pi):", 4 * chi[pi, pi, 0])
```

### Normalisation des susceptibilités

- `spin_susc_full` est $\int_0^\beta d\tau\, \langle S_z(\tau) S_z\rangle$. **Multipliez par 4** pour obtenir la susceptibilité de $m = n_\uparrow - n_\downarrow = 2S_z$.
- `charge_susc_full` est $\frac12 \int_0^\beta d\tau\, \langle \delta n(\tau)\, \delta n\rangle$. **Multipliez par 2** pour obtenir la susceptibilité de $n = n_\uparrow + n_\downarrow$.

### Peut-on se fier au résultat ?

| Entrée de `/df/status` | Valeur correcte | Signification |
| :---- | :--------- | :------ |
| `converged` | 1 | Les itérations des fermions duaux ont convergé. Sinon, n'utilisez pas les résultats, même s'ils ont été enregistrés avec un avertissement. |
| `ladder_valid` | 1 | La série en échelle converge : la self-énergie a une valeur finie et un sens. |
| `susc_valid` | 1 | De même pour les susceptibilités. |
| `max_eigenvalue` | inférieure à 1 | À 1, la série en échelle cesse de converger. Près de 1, toutes les erreurs sont amplifiées. |
| `dmft_mismatch` | inférieure à 1e-3 | Écart entre les données d'entrée et une solution DMFT convergée. Le bruit statistique et un [`kpts`](#fréquences-et-impulsions) trop petit y contribuent. |

Ces entrées ne renseignent pas sur la précision du résultat, voir [plus bas](#limites-connues-et-précision).

**Si la série en échelle ne converge pas**, `opendf_run` s'arrête avec le code de sortie 2 (1 pour toutes les autres erreurs), et seul le groupe `status/` est enregistré, dans `df.partial/df.h5`. Le plus souvent, la solution DMFT est alors instable vis-à-vis de l'antiferromagnétisme : augmentez la température ou diminuez $U$. Des calculs trop courts peuvent aussi en être la cause.

**Un avertissement signalant que la série en échelle diverge dans une des premières itérations** est sans conséquence si le résultat final est valide (`ladder_valid` vaut 1). Lorsque `opendf` détecte cette divergence au cours des itérations, il continue avec une série en échelle tronquée après 100 pas, ce qui ramène en général à une solution pour laquelle cette série converge. Un résultat qui dépend encore de la série tronquée est refusé, y compris si le calcul s'est arrêté avant de converger. Pour enregistrer un tel calcul, définissez `allow_bs_divergence = 1`.

Après un tel avertissement, refaites le calcul avec un autre `df_sc_mix`. Il devrait donner la même solution : `ladder_valid` ne vérifie ni que la solution est unique, ni qu'elle est causale. `opendf` affiche un avertissement si $\mathrm{Im}\,G(\mathbf k, i\omega) > 0$ pour une fréquence $\omega > 0$.

## Limites connues et précision

- Une seule bande, phase paramagnétique, interaction locale uniquement.
- Seules les fréquences définies par `NOMEGA4` et `NOMEGA4_BOSE` sont prises en compte, sans correction pour les autres.

**La précision d'un résultat obtenu avec les fermions duaux ne peut pas être estimée de manière fiable**, et `opendf` ne donne pas de barres d'erreur. Faites varier les paramètres et la qualité des données DMFT, chaque calcul dans son propre répertoire, et vérifiez que les résultats ne changent pas :

- **fréquences et impulsions** : `NOMEGA4`, `NOMEGA4_BOSE`, `kpts` ;
- **données DMFT** : `MAX_TIME`, `MAX_IT`, `vertex_factor`, et `SEED` pour les erreurs statistiques.

Des résultats stables ne montrent pas à quel point l'approximation des fermions duaux est bonne en elle-même.

## Comment les programmes fonctionnent ensemble

Les trois programmes et les fichiers qu'ils échangent :

| Programme | Rôle | Lit | Écrit |
| :------ | :--- | :---- | :----- |
| [`dca`](/documentation/methods/dmft/dca) | la boucle DMFT (DCA à un site) ; lance `ctaux` à chaque itération | `G0_next.h5` de l'itération précédente | le bain de l'itération suivante, `G0_next.h5` ; $G$, $\mathcal G_0$ et $\Sigma$ dans `Greens_0.h5` |
| `ctaux` | résout le problème d'impureté par Monte-Carlo ; à l'étape 2, mesure aussi la fonction de Green à deux particules $G_4$ | $\mathcal G_0$ fourni par `dca` | `sim.h5` |
| `opendf` | calcule le vertex à partir de $G$ et $G_4$, puis les résultats des fermions duaux | `vertex/sim.h5`, `vertex/Greens_0.h5` | `df/df.h5` |

On fait converger la DMFT sans mesurer $G_4$, car cette mesure rend chaque échantillon Monte-Carlo plusieurs fois plus coûteux.

**Poursuivre à la main.** Chaque répertoire contient le fichier de paramètres (`dca.ini` ou `opendf.ini`), la commande (`command.sh`) et le journal. Copiez ces fichiers dans un nouveau répertoire à côté de l'original, modifiez-les et lancez-y `sh command.sh`. Les commandes suivantes mesurent à nouveau $G_4$ avec une autre graine, et font la moyenne des deux calculs :

```ShellSession
mkdir vertex2
cp vertex/dca.ini vertex/command.sh vertex2/
sed -i 's/^SEED = .*/SEED = 101/' vertex2/dca.ini
(cd vertex2 && sh command.sh)
opendf --lattice=square --kpts=32 --input=vertex/sim.h5,vertex2/sim.h5 --output=df2.h5
```

`opendf_run` prend $G$, $\Sigma$ et $G_4$ dans un même calcul, ce qui est préférable pour les susceptibilités. À la main, $G$ et $\Sigma$ peuvent provenir d'un calcul séparé. `opendf` lit aussi les données d'autres solveurs d'impureté, pour davantage de réseaux : triangulaire, et cubique à trois et quatre dimensions. Voir le [README](https://github.com/ALPSim/ALPS/blob/master/src/apps/dmft/opendf/README.md).

## Références

OpenDF a été écrit par Andrey E. Antipov, avec des contributions de James LeBlanc, de Yang Yu et de l'utilisateur GitHub kpwh23 ([CQMP/opendf](https://github.com/CQMP/opendf)). Tobias Wolf l'a intégré à ALPS et a corrigé certains aspects numériques du code ; ses résultats diffèrent donc légèrement de ceux du programme d'origine.

Lorsque vous publiez des résultats obtenus avec `opendf_run`, citez l'article présentant la version d'ALPS, indiqué sur la page [Papers](/documentation/pubs/papers/), ainsi que les articles listés au début de `vertex/dca.log` et de `df/opendf.log`.

- A. N. Rubtsov, M. I. Katsnelson and A. I. Lichtenstein, Dual fermion approach to nonlocal correlations in the Hubbard model, [Phys. Rev. B 77, 033101 (2008)](https://doi.org/10.1103/PhysRevB.77.033101).
- H. Hafermann, G. Li, A. N. Rubtsov, M. I. Katsnelson, A. I. Lichtenstein and H. Monien, Efficient perturbation theory for quantum lattice models, [Phys. Rev. Lett. 102, 206401 (2009)](https://doi.org/10.1103/PhysRevLett.102.206401).
- A. E. Antipov, J. P. F. LeBlanc and E. Gull, opendf – an implementation of the dual fermion method for strongly correlated systems, [Physics Procedia 68, 43 (2015)](https://doi.org/10.1016/j.phpro.2015.07.107).
