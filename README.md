# Scripts v3 de verification (pre-enregistrement OpenMIBOOD, post-v2.5.3)

Statut : proposition. A-030 doit couvrir ces scripts (decision 5) avant tout tag. Aucun tag n'est cree par ce kit.

Contenu
- count_clusters_v3.py : comptage de grappes par imglist, options --exclude et --fail-on-overlap (code 3 ; le code 2 reste prioritaire).
- count_clusters_tests/ : run_tests.sh (14 controles) et fixtures SYNTHETIQUES. Aucun fichier OpenMIBOOD reel.
- ehkscci_checks_v3.py : copie de votre script v3 si EHK_SRC est fourni a setup_repo.sh.
- MANIFEST_A030.sha256 : empreintes SHA-256 de tous les fichiers du depot (genere par setup_repo.sh).

Limites
- Depot autonome : il ne descend pas du commit v2.5.3 (00cd27dd...). Pour le tag v2.5.4, copiez ces fichiers dans votre depot d'origine, a partir de v2.5.3.
- Le jeu "corrige" de train_oasis3.txt est une reconstruction (OAS30007 remplace OAS30003) : son empreinte differe de celle de votre archive.
- L'empreinte du document A-030 devra etre ajoutee en ligne 1 de MANIFEST_A030.sha256 une fois A-030 finalise.
- Les empreintes garantissent l'identite des fichiers, pas la validite scientifique.
