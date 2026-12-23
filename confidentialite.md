# Politique de confidentialité de SkyLibre

*Dernière mise à jour : 23 décembre 2026 (retours envoyés depuis l'application, serveur de SkyLibre)*

SkyLibre est une application Android gratuite, développée par un particulier, pour piloter les drones Parrot (Bebop 2, ANAFI, Disco), avec ou sans manette SkyController. SkyLibre est une application indépendante, non affiliée à Parrot.

**En résumé : SkyLibre ne demande aucun compte et ne revend rien. Le développeur ne reçoit que les journaux et les retours que vous choisissez de lui envoyer.** Ce qui est décrit ci-dessous est ce que l'application envoie à des services tiers pour fonctionner.

## 1. Données qui restent sur votre téléphone

- **Position du téléphone** (GPS) : utilisée sur le téléphone pour afficher la carte, calculer la distance au drone, le Follow Me (la position est alors envoyée **au drone seulement**, par sa liaison Wi-Fi), et la météo (voir point 2).
- **Carnet de vol, journal de l'application, parcours (Flight Plan), réglages** : enregistrés uniquement sur votre téléphone. Le journal n'est envoyé que si **vous** touchez le bouton 📤 puis choisissez « Au développeur » (envoi par votre propre application e-mail à skylibreapp@gmail.com) ou un autre destinataire.
- **Journaux envoyés au développeur** : ils contiennent le déroulé technique des vols (positions GPS du drone, états du drone, messages de l'application), le modèle du téléphone et la version d'Android, ainsi que votre adresse e-mail et le texte que vous ajoutez. Ils servent uniquement à corriger les problèmes de l'application. Ils sont lus par le développeur et analysés avec l'aide d'un assistant d'intelligence artificielle (Claude, d'Anthropic). Ils ne sont ni revendus ni utilisés pour de la publicité, et vous pouvez demander leur suppression à tout moment par e-mail.
- **Retours envoyés depuis l'application (facultatifs)** : trois envois, jamais sans votre accord.
  - **La question du 3e lancement** (« qu'est-ce qui te manque le plus ? ») : votre réponse et le texte que vous ajoutez, la version de l'application, le modèle du téléphone, la version d'Android, la langue et le pays du téléphone. Ni nom, ni adresse e-mail, ni position.
  - **Le journal après chaque vol réel**, seulement si vous avez répondu « Oui, à chaque vol » (réglable à tout moment dans les réglages du drone, « Envoyer le journal après chaque vol ») : le même contenu qu'un journal envoyé par e-mail (déroulé du vol, positions GPS du drone, états du drone et du téléphone), sans votre adresse e-mail. Jamais pour le simulateur.
  - **L'essai guidé au sol** : vos réponses aux 5 gestes et le journal, quand vous touchez « Envoyer l'essai ».

  Ces envois sont rattachés à un numéro calculé à partir du téléphone (le même que pour les codes testeurs), pas à votre nom. Ils sont gardés **60 jours** au plus sur le serveur de SkyLibre, puis effacés automatiquement. Ils ne servent qu'à corriger et améliorer l'application (lus par le développeur, avec l'aide d'un assistant d'intelligence artificielle, Claude, d'Anthropic), ne sont ni revendus ni partagés. Pour en demander la suppression avant : skylibreapp@gmail.com.
- **Photos et vidéos** : restent dans le drone et dans la galerie de votre téléphone.
- **Micro (commande vocale, facultative)** : seulement si vous activez la commande vocale, et seulement sur l'écran de pilotage. La reconnaissance de la voix se fait **entièrement sur le téléphone**, sans internet : aucun son ni aucune parole n'est enregistré ni envoyé. Seules les phrases comprises comme des commandes sont notées dans le journal de l'application (sur le téléphone). Le modèle de reconnaissance vocale en français (Vosk, licence Apache 2.0) est téléchargé une fois depuis alphacephei.com ou huggingface.co quand vous activez la fonction.
- L'application ne lit pas vos contacts, vos messages ni vos autres fichiers.

## 2. Données envoyées à des services tiers pour faire fonctionner l'application

Ces services reçoivent l'adresse IP de votre téléphone (comme pour toute connexion internet) et les informations strictement nécessaires :

| Service | Pourquoi | Ce qui est envoyé |
|---|---|---|
| Bright Sky (prévisions du Deutscher Wetterdienst) et MET Norway | Météo « Puis-je voler ? » | Les coordonnées du lieu (arrondies) |
| IGN (Géoplateforme) et Esri | Photos aériennes de la carte, zones drones officielles | Les numéros des « tuiles » de carte affichées (donc la zone regardée) |
| Office fédéral de l'aviation civile suisse (geo.admin.ch), Direction de l'aviation civile du Luxembourg (geoportail.lu), skeyes Droneguide (Belgique) | Zones drones officielles en Suisse, au Luxembourg et en Belgique | Les tuiles de carte affichées, ou la zone d'environ 20 km autour du drone ; en Suisse, la position du drone (pour connaître la zone où il se trouve) |
| DFS / ministère fédéral allemand des transports (carte dipul, uas-betrieb.de) | Zones drones officielles en Allemagne | Les tuiles de carte affichées ; la position du drone (pour connaître la zone où il se trouve) |
| Luftfartstilsynet (dronesoner.no, Norvège), LFV (dronechart.lfv.se, Suède), Traficom (Finlande), Trafikstyrelsen (via ArcGIS Online, Danemark) | Zones drones officielles de ces pays | Rien de particulier : le fichier complet des zones du pays est téléchargé (au plus une fois par jour) quand la carte ou le drone est dans ce pays |
| FAA (Federal Aviation Administration, États-Unis, via ArcGIS Online / Esri) | Zones drones officielles aux États-Unis (plafonds autour des aéroports, zones de sécurité nationale, zones interdites, stades) | La zone d'environ 20 km autour du drone ou de la carte affichée (seulement aux États-Unis) |
| Amazon Web Services (Terrain Tiles) | Relief du terrain pour les parcours | Les numéros des tuiles de relief de la zone |
| Google Play | Installation, mises à jour, achat « Sans pub » | Géré par Google selon ses propres règles |

Ces requêtes partent directement de votre téléphone vers ces services. SkyLibre a aussi son propre petit serveur (hébergé par Cloudflare) pour : vérifier l'achat de SkyLibre Pro et les codes testeurs, le classement en ligne des exercices (pseudo et scores) et recevoir les retours facultatifs décrits au point 1.

## 3. Publicité

La version gratuite affiche des publicités fournies par **Google AdMob** (jamais sur l'écran de pilotage). AdMob peut utiliser l'identifiant publicitaire de votre appareil et des informations comme l'adresse IP pour afficher des annonces, mesurer leur efficacité et lutter contre la fraude. Dans l'Union européenne, votre consentement est demandé au premier lancement et vous pouvez le modifier à tout moment depuis l'application.

- Règles de confidentialité de Google : https://policies.google.com/privacy
- Comment Google utilise les données des applications partenaires : https://policies.google.com/technologies/partner-sites

Vous pouvez réinitialiser ou supprimer votre identifiant publicitaire dans les réglages Android (Google > Annonces). L'achat unique « Sans pub » supprime les publicités.

## 4. Achats

Les achats (« Sans pub », SkyLibre Pro, dons) sont traités entièrement par **Google Play**. SkyLibre ne voit jamais vos informations de paiement.

## 5. Enfants

SkyLibre n'est pas destinée aux enfants de moins de 13 ans.

## 6. Vos droits

En dehors des journaux et des retours que vous choisissez d'envoyer (voir point 1), et du pseudo et des scores du classement si vous y participez, le développeur ne détient aucune donnée vous concernant. Pour consulter ou supprimer un journal envoyé, écrivez à skylibreapp@gmail.com. Pour effacer tout ce que l'application a enregistré sur votre téléphone, désinstallez-la ou videz ses données dans les réglages Android. Pour les données traitées par Google (publicité, achats), utilisez https://myaccount.google.com.

## 7. Contact

Pour toute question : **skylibreapp@gmail.com**

En cas de modification de cette politique, la date en haut de la page sera mise à jour.
