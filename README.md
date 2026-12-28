# RésiTerre

**Outil de diagnostic d'exposition aux risques majeurs, conçu et développé par Mahel Chéour.**

Ouvrir l'outil : https://mahel-chr.github.io/resiterre/

Version précédente, conservée : https://mahel-chr.github.io/resiterre/version-precedente/

Carte web des risques majeurs, bâtiment par bâtiment, à partir de 24 sources publiques interrogées en direct.

## Outils

- **Tous les risques** : plans de prévention, inondation, sols, feu de forêt, sols pollués, industrie. Une ligne par risque, avec la part de bâtiments concernés.
- **Inondation** : bâtiments inondés, routes coupées et secteurs isolés, scénario par scénario.
- **Feu de forêt** : distance aux massifs, débroussaillement, secteurs desservis par une seule voie.

## Fonctions

- Recherche par adresse, par commune ou par position, sur une zone de 16 km² au plus.
- Fiche de chaque bâtiment, avec un lien vers chaque source.
- PM1 (plans naturels et miniers) et PM3 (plans technologiques) comptés et affichés séparément.
- 23 cartes thématiques, vue 3D avec relief et niveau d'eau du scénario.
- Secteurs prioritaires : carreaux de 200 m classés selon huit facteurs.
- Fiches de crise pour les écoles, les établissements de santé, les services de secours et les campings.
- Rapport imprimable, carte en PNG, export CSV et GeoJSON.
- Espace Apprendre : vocabulaire, réglementation, consignes, méthode de calcul.

## Sources

IGN (BD TOPO : bâtiments, réseau routier, établissements, végétation, hydrographie ; altimétrie RGE ALTI ; Géoplateforme ; zonage des obligations légales de débroussaillement), Géoportail de l'urbanisme (servitudes PM1 et PM3, zonage des PLU, documents d'urbanisme), Géorisques et base GASPAR (procédures, catastrophes naturelles, TRI, PAPI, DICRIM, sismicité, radon, installations classées, installations nucléaires, sites et sols pollués, canalisations), BRGM (exposition au retrait-gonflement des argiles, carte 2026 ; cavités ; mouvements de terrain), Vigicrues (zones d'inondation) et Hub'eau (hauteurs mesurées en temps réel), zonages réglementaires au standard CNIG publiés par les services de l'État, INSEE (données carroyées à 200 m), Référentiel national des bâtiments, Base adresse nationale, data.gouv.fr.

## Auteure

**Mahel Chéour**, géographe des risques et SIG, Master 2 Dynamiques des Milieux et des Risques, Université Paris 1 Panthéon-Sorbonne. Contact : mahelchr@gmail.com

Licence MIT.
