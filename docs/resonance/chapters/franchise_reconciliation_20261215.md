# Rapprochement des cibles — passe 03

Contrôle documentaire des 446 pistes contre les 340 cibles historiques. Les alias stricts ne doivent pas créer de nouvelles cibles ; les relations parent/enfant ne prouvent pas la présence du fichier enfant. Aucun PNG physiquement relu dans cette passe.

| Piste | Cible historique | Décision | PNG / refus du parent |
|---|---|---|---|
| AUD-080 | `odessa_hl2` | Même identité ; variante éventuelle à préciser | 1 / 1 |
| AUD-192 | `defective_turret_portal2` | Alias de sujet ; pas de nouvelle cible sans différence | 1 / 1 |
| AUD-117 | `proj_headcrab_canister_hl2` | Même objet ; vérifier modèle et usage décor | 1 / 0 |
| AUD-263 | `proj_headcrab_canister_hl2` | État FX enfant, pas nouvelle famille | 1 / 0 |
| AUD-262 | `proj_magnusson_device_ep2` | État impact enfant | 1 / 0 |
| AUD-267 | `archive_borealis_hl2_cut` | Sous-lieu, pas alias strict | 1 / 0 |
| AUD-291 | `archive_icegun_ep3` | Variantes enfant à documenter | 1 / 0 |
| AUD-292 | `archive_blob_ep3` | Variantes enfant à documenter | 1 / 0 |
| AUD-264 | `archive_air_exchange_hl2` | Alias confirmé | 1 / 0 |
| AUD-068 | `STG_EXT_DECAY_DORMITORIES` | Sous-lieu à comparer | 1 / 0 |
| EXT-016 | `STG_EXT_HLDM_CONTAMINATION` | Alias confirmé | 9 / 0 |
| EXT-017 | `STG_EXT_HLDM_POOL_PARTY` | Alias confirmé | 2 / 0 |
| EXT-018 | `STG_EXT_HLDM_DISPOSAL` | Alias confirmé | 1 / 0 |
| EXT-019 | `STG_EXT_HLDM_ROCKET_FRENZY` | Alias confirmé | 2 / 0 |
| EXT-014 | `STG_EXT_HLDM_ROCKET_FRENZY` | Doublon de EXT-019 ; édition HL25 | 2 / 0 |
| EXT-015 | `STG_EXT_HLDM_POOL_PARTY` | Doublon de EXT-017 ; édition HL25 | 2 / 0 |

## Contrôle de qualité des pistes

- AUD-135 (Fast Headcrab HLA), AUD-141 (prison guard), AUD-142 (Hazmat) : bloquer la production avant preuve d'une variante distincte.
- AUD-159/160/196/197/198 : reclasser comme accessoires interactifs, pas combattants par défaut.
- AUD-189/190 : portraits narratifs, pas combattants par défaut.
- AUD-156 : équipement, pas véhicule.
- AUD-238/239 : accessoires/machines de décor, pas véhicules jouables par défaut.
- AUD-257/258 : états d'ouverture et fermeture des portails, rattacher aux familles par jeu et couleur.
- AUD-259/260 : états de gel, rattacher aux familles répulsif/propulsif/conversion.
- AUD-240 à 250 : distinguer moteur, matière et état FX ; pas de nouveau projectile si impact d'une famille existante.
- EXT-036 et suivants : comparer le modèle exact, ne pas supposer que le pack HD remplace chaque modèle listé.

## Statuts de suivi

340 cibles historiques (250 avec candidat, 90 sans candidat), 446 pistes brutes dont 16 rapprochements documentés, 70 fiches originales de conception. Les 856 lignes brutes ne constituent pas 856 assets uniques. Les autres pistes restent à vérifier. Les alias confirmés ne modifient pas le compteur historique.
