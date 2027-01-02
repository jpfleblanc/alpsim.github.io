---
title: DMFT-10 Fermions duaux
math: true
toc: true
---

## Corrélations spatiales au-delà de la DMFT avec OpenDF

Sur le réseau carré, le modèle de Hubbard à demi-remplissage présente à basse température de fortes fluctuations antiferromagnétiques, de vecteur d'onde $\mathbf Q = (\pi,\pi)$. Elles diffusent les électrons, avec une intensité qui dépend de l'impulsion : sur la surface de Fermi, la self-énergie devient plus grande au point antinodal $(\pi,0)$ qu'au point nodal $(\pi/2,\pi/2)$. La DMFT à un site ne peut pas le montrer, car sa self-énergie est la même pour toutes les impulsions.

Dans ce tutoriel, nous ajoutons ces fluctuations à une solution DMFT au moyen des fermions duaux ([Rubtsov *et al.* (2008)](https://doi.org/10.1103/PhysRevB.77.033101), [Hafermann *et al.* (2009)](https://doi.org/10.1103/PhysRevLett.102.206401)). Les résultats sont la self-énergie $\Sigma(\mathbf k, i\omega_0)$ et la susceptibilité de spin statique $\chi(\mathbf q)$. L'ensemble du calcul prend environ quatre minutes sur un cœur.

{{< callout type="info" >}}
Ces programmes ne figurent pas dans ALPS 3.1.0. [Compilez la branche `master` à partir des sources](/start/source) avec l'option CMake supplémentaire `-DALPS_ENABLE_NFFT=ON` et les bibliothèques FFTW et NFFT (`libfftw3-dev` et `libnfft3-dev` sous Ubuntu). Les fichiers du tutoriel s'installent avec `cmake --install <build directory> --component tutorials`. L'analyse nécessite Python avec `numpy`, `h5py` et `matplotlib`.
{{< /callout >}}

### Modèle

Nous étudions le modèle de Hubbard sur le réseau carré,

$$
\begin{aligned}
\hat{H} = {}& -t\sum_{\langle i,j\rangle,\sigma} \hat{c}^\dagger_{i\sigma}\hat{c}_{j\sigma} \\
& + U\sum_i \left(\hat{n}_{i\uparrow}\hat{n}_{i\downarrow} - \frac{\hat{n}_{i\uparrow}+\hat{n}_{i\downarrow}}{2}\right) - \mu\sum_{i,\sigma}\hat{n}_{i\sigma},
\end{aligned}
$$

avec la dispersion $\varepsilon_{\mathbf k} = -2t(\cos k_x + \cos k_y)$, à $U/t=2$ et $T/t=1/3$. Avec l'interaction sous cette forme, $\mu=0$ correspond au demi-remplissage. [Schäfer *et al.* (2021)](https://doi.org/10.1103/PhysRevX.11.011058) ont comparé de nombreuses méthodes, dont les fermions duaux, pour cette valeur de $U$.

La DMFT remplace le réseau par un seul site en interaction plongé dans un bain décrit par la fonction d'hybridation $\Delta(i\omega_n)$. La méthode des fermions duaux part de cette solution et traite comme une perturbation ce que la DMFT néglige, c'est-à-dire la différence $\varepsilon_{\mathbf k} - \Delta(i\omega_n)$. L'interaction dans ce développement est le **vertex** : l'interaction effective de deux électrons sur l'impureté de la DMFT, calculée à partir de la fonction de Green à deux particules de cette impureté. Nous utilisons l'approximation des diagrammes en échelle (*ladder*) : elle inclut la diffusion répétée de deux particules, par laquelle se forment les fluctuations de spin et de charge, et néglige les processus plus complexes.

### Ce que fait `opendf_run`

`opendf_run` est un script fourni avec ALPS. Il lance pour vous les programmes d'ALPS à partir d'un seul fichier de paramètres, en trois étapes :

1. Le programme `dca`, avec le solveur `ctaux`, fait converger la DMFT (répertoire `dmft/`).
2. Les mêmes programmes effectuent une itération plus longue, qui mesure la fonction de Green à deux particules (`vertex/`).
3. `opendf_run` lance ensuite le code `opendf` d'ALPS sur ce résultat (`df/`).

Le script lui-même ne contient aucune physique. Il transmet les fichiers et les paramètres d'un programme au suivant, et les conserve dans les trois répertoires.

### Le fichier de paramètres

Le fichier <a class="alps-download" href="https://raw.githubusercontent.com/ALPSim/ALPS/master/tutorials/dmft-10-opendf/params.ini" data-filename="params.ini" target="_blank" rel="noopener">`params.ini`</a> décrit tout le calcul :

```ini
lattice = square
U = 2
t = 1
BETA = 3
MU = 0                   # half filling
kpts = 32

MAX_IT = 6               # DMFT iterations
MAX_TIME = 18            # seconds per DMFT iteration
vertex_factor = 8        # the four-point run is 8 times as long: 144 seconds
NOMEGA4 = 10             # fermionic frequencies of the vertex
NOMEGA4_BOSE = 4         # bosonic frequencies of the vertex
SEED = 21

# MPI processes: passed to mpirun -n for ctaux, and for the DF loop of opendf; needs ALPS built with MPI
processes = 1
```

`NOMEGA4` et `NOMEGA4_BOSE` déterminent le nombre de fréquences mesurées à l'étape 2 : ici 20 fréquences fermioniques ($n=-10\ldots9$) et 9 bosoniques ($m=-4\ldots4$). Le coût d'un balayage Monte-Carlo à cette étape croît rapidement avec `NOMEGA4` : nous prenons 10 au lieu de la valeur par défaut 64 pour que le calcul reste court.

`MAX_TIME` fixe le temps, et non le nombre de balayages ; vos valeurs différeront donc légèrement de celles ci-dessous. Avec `SWEEPS` au lieu de `MAX_TIME`, les résultats sont reproductibles ([détails](../../../documentation/methods/dmft/opendf#temps-et-balayages)).

### Lancer la simulation

Commencez dans un répertoire vide :

```bash
export PATH=/path-to-alps-installation/bin:$PATH
mkdir dmft10 && cd dmft10
cp /path-to-alps-installation/share/alps/tutorials/dmft-10-opendf/* .
opendf_run params.ini
```

Si vous ajoutez `--processes=4` à la fin de la dernière ligne, les programmes utilisent quatre cœurs.

L'étape 1 fait converger la DMFT :

```text
square lattice, U = 2, t = 1, BETA = 3, MU = 0

DMFT: 6 iterations of 18 s, in dmft/
  iteration   Im Sigma(iw0)   change of the bath        sweeps
          1        -0.10065                             236800
          2        -0.10466              0.01924        237384
          3        -0.10627              0.00084        233192
          4        -0.10499              0.00063        236796
          5        -0.10503              0.00040        231208
          6        -0.10407              0.00025        239192
  Settled: in each of the last two iterations the bath (1/G0 at the ten lowest frequencies)
  changed by less than 0.02 t, and Sigma(iw0) by less than 5 % or 0.005 t.
```

Les valeurs de la colonne `change of the bath` doivent diminuer jusqu'à ce qu'il ne reste que le bruit statistique. Il faut ici deux ou trois itérations, mais davantage à plus basse température ou pour un $U$ plus grand. `Settled` peut aussi apparaître par hasard : regardez donc toujours aussi le tableau. L'étape 2 mesure la fonction de Green à deux particules, et l'étape 3 lance `opendf` :

```text
Four-point measurement: one iteration of 144 s (8 x MAX_TIME) from the last bath, in vertex/
  done in 144 s, 1452376 sweeps

OpenDF: runs the ALPS code opendf, in df/
  done in 1 s

  Dual fermion iterations: converged after 14, residual 5.57588e-08
  Ladder: converges, largest leading eigenvalue 0.364616
  Bosonic frequencies in the self-energy: 5 of the 5 non-negative ones of the vertex
  Self-energy at the lowest Matsubara frequency, mu = 0:
    k = (0.500 pi, 0.500 pi): Re 0, Im -0.107879
    k = (1.000 pi, 0.000 pi): Re 0, Im -0.121824
  Largest static susceptibility, with the lattice bubble:
    spin_susc_full 0.432304 at q = (1.000 pi, 1.000 pi)
    charge_susc_full 0.197075 at q = (1.000 pi, 1.000 pi)
    (the susceptibility of n_up - n_dn is 4 times that of spin)
```

Vérifiez que les itérations des fermions duaux ont convergé et qu'il n'y a pas d'avertissement. `Ladder: converges` signifie que la somme des contributions de la diffusion répétée est finie. C'est indispensable, sinon les valeurs n'ont pas de sens. La valeur propre indiquée sur cette ligne montre à quel point le système est proche de l'ordre magnétique : elle doit être inférieure à 1. Le résultat se trouve dans `df/df.h5`.

Si vous arrêtez le calcul, relancez la même commande : le calcul reprendra. Sur un cluster, utilisez le script de job <a class="alps-download" href="https://raw.githubusercontent.com/ALPSim/ALPS/master/tutorials/dmft-10-opendf/job.sh" data-filename="job.sh" target="_blank" rel="noopener">`job.sh`</a> ([détails](../../../documentation/methods/dmft/opendf#sur-un-cluster)).

### Données de sortie et figures

Le script <a class="alps-download" href="https://raw.githubusercontent.com/ALPSim/ALPS/master/tutorials/dmft-10-opendf/analyze.py" data-filename="analyze.py" target="_blank" rel="noopener">`analyze.py`</a> vérifie l'état du résultat, affiche les valeurs pour quelques impulsions et écrit la figure `opendf.png` :

```bash
python3 analyze.py
```

```text
Status of opendf, df/df.h5
  converged = 1  ladder_valid = 1  susc_valid = 1  max_eigenvalue = 0.365  dmft_mismatch = 3.49e-05

Self-energy at the lowest Matsubara frequency, and static spin susceptibility
                                      df/df.h5
  k or q         Re Sigma  Im Sigma   chi_spin
  (0,0)            -0.0333   -0.0913     0.5448
  (pi,0)            0.0000   -0.1218     0.5085
  (pi,pi)           0.0333   -0.0913     1.7292
  (pi/2,pi/2)       0.0000   -0.1079     0.6982
  DMFT              0.0000   -0.1044           
```

`chi_spin` est la susceptibilité de $n_\uparrow - n_\downarrow$, soit quatre fois celle de $S_z$, qui est la valeur enregistrée dans le fichier.

![Parties réelle et imaginaire de la self-énergie à la plus basse fréquence de Matsubara, et susceptibilité de spin statique, le long de (0,0), (pi,0), (pi,pi), (0,0)](/figs/dmft10_dual_fermions.png)

Les lignes pointillées correspondent à la DMFT, les courbes aux fermions duaux.

- **Self-énergie.** La DMFT donne une seule valeur pour toutes les impulsions. Avec les fermions duaux, $\lvert\mathrm{Im}\,\Sigma\rvert$ est plus grand de 13 % au point antinodal $(\pi,0)$ qu'au point nodal $(\pi/2,\pi/2)$. En dehors de la surface de Fermi, il est plus petit qu'en DMFT. La partie réelle a le même signe que $\varepsilon_{\mathbf k}$ : elle élargit donc la bande.
- **Susceptibilité de spin.** Le maximum étroit en $\mathbf Q=(\pi,\pi)$ révèle les fluctuations antiferromagnétiques.

### Résumé et perspectives

Les fermions duaux transforment une solution DMFT en une self-énergie qui dépend de l'impulsion. Pour aller plus loin, utilisez un nouveau répertoire pour chaque calcul, et comparez les résultats avec `python3 analyze.py A/df/df.h5 B/df/df.h5`.

1. Abaissez la température à $T/t=0.25$ avec `--BETA=4`. Comment changent la valeur propre de la ligne `Ladder` et la différence entre $(\pi,0)$ et $(\pi/2,\pi/2)$ ?
2. Refaites le calcul avec trois autres valeurs de `--SEED`. Quelles sont les erreurs statistiques sur $\Sigma(\pi,0)$ et $\chi(\pi,\pi)$, que `opendf` ne calcule pas ?
3. Utilisez `--NOMEGA4` égal à 6, 8 et 10, et tracez $\chi(\pi,\pi)$ en fonction de $1/$`NOMEGA4`. De combien la susceptibilité change-t-elle encore, et qu'obtenez-vous en extrapolant à $1/$`NOMEGA4`$\,=0$ ?
4. Ne gardez que les fluctuations statiques : renommez `df` et lancez `opendf_run params.ini --stage=df --nbosonic=1`. Laquelle change le plus, la partie réelle ou la partie imaginaire de $\Sigma$ ?
5. Ajoutez un saut entre seconds voisins avec `--lattice=square_nnn --tprime=-0.25`. Où $\lvert\mathrm{Im}\,\Sigma\rvert$ est-il maintenant le plus grand ? `MU = 0` ne correspond plus au demi-remplissage.

La [page de référence](../../../documentation/methods/dmft/opendf) décrit les paramètres, la sortie et les limites.
