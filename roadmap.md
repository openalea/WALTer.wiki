1) Polygone Error : CaribuRunError liée à la présence de triangles nuls


2) Hétérogénéité spatiale dans la répartition du PAR (plantes du Nord moins éclairées que celles du Sud)


3) KeyErrors pour les simulations avec un début de régression des talles tôt (paramètre t_beg_reg faible)


4) ValueError ou TypeError ou AttributeError pour les simulations avec un nombre final de feuilles par plante élevé


5) Création / suppression de GAI pour un temps thermique donné : les plantes se développent ou régressent alors qu'il n'y a pas d'évolution du temps thermique


6) Variation importante du PAR perçu d'un jour à l'autre pour une plante donnée