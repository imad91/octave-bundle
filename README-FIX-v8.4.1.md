# Bundle v8.4.1 — correctif fermeture (11/12/2026)

La sonde Kaggle v1 (téléchargement GitHub, tar v8) a échoué en 5 s :
`octave --version` rc=127, `libGraphicsMagick-Q16.so.3` introuvable.

Cause racine : la fermeture .deb avait été calculée sur une VM où Octave
était déjà installé (run local Chikusei) — `apt-get install --print-uris`
n'a donc pas listé les paquets déjà installés, et le bundle ne les
contenait pas. Le test local passait parce que la VM fournissait ces
libs système.

Correctif : audit statique complet (705 ELFs, NEEDED vs arbre vs
`ldconfig -p` de l'image Kaggle, inventaire récupéré par sonde
`fatimazahra92/kaggle-image-libs-probe`, 943 libs / 1159 paquets).
5 SONAMEs réellement manquants ; 3 ajoutés (leurs paquets .deb
dépaquetés dans l'arbre) :
- libgraphicsmagick-q16-3t64 (libGraphicsMagick-Q16.so.3, requis par
  liboctinterp — bloquait le démarrage d'Octave)
- libcolamd3 (libcolamd.so.3, requis par liboctinterp)
- libsuitesparseconfig7 (libsuitesparseconfig.so.7, requis par
  liboctave + liboctinterp)
2 restants, volontairement non ajoutés (jamais chargés par les ancres) :
- libgallium (requis seulement par libEGL_mesa — pas de contexte GL)
- libpetsc_real.so.3.19 (requis seulement par les modules Sundials-PETSc)

Arbre : 212 Mo / 3 847 fichiers (v8 : 209 Mo / 3 828).
