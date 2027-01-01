# Registre des demandes

**Un registre des demandes pour les petites entreprises, local d'abord, aucun compte, aucun abonnement : brouillons de relance écrits en français, anglais et espagnol, interface en 76 langues.**

**Outil en ligne :** https://oviainc.github.io/reply-register/

![Flux de travail : consigner la demande, minuteur de première réponse, relance à partir du registre](assets/workflow.svg)

![Aperçu de l'outil : tableau du registre et chiffres du tableau de bord](assets/preview.svg)

## Ce que nous avons construit

Nous avons construit ce registre contre la façon silencieuse dont les petites entreprises perdent du travail : une demande arrive, la journée avance, et au moment où quelqu'un répond, la personne qui a écrit est déjà partie ailleurs. La demande n'a jamais été refusée. La réponse n'est simplement jamais arrivée à temps. Ici, chaque demande se consigne une fois, se chronomètre dès son arrivée et se relance à partir de son propre registre.

Avec cet outil, nous :

- Ouvrons sur une **entreprise fictive de démonstration**, Verano Studio, dont les demandes de démonstration en anglais, en français et en espagnol portent une bannière clairement indiquée, pour que les minuteurs, la liste des retards et les brouillons de relance aient déjà de quoi travailler ; un clic efface la démonstration définitivement et repart de zéro
- Consignons **chaque demande entrante** au même endroit : date et heure de réception, canal (courriel, téléphone, formulaire web, réseaux sociaux, en personne ou autre), nom du contact, coordonnée du contact, objet et langue de la demande (français, anglais ou espagnol)
- Gardons un **minuteur de première réponse en direct** sur chaque demande ouverte, qui compte le temps écoulé depuis son arrivée, pour que l'attente soit visible sur le registre au lieu de vivre dans les mémoires
- Consignons le moment où la **première réponse est envoyée**, sur la demande elle-même, pour que le temps de réponse soit un fait du registre et non une estimation après coup
- Enregistrons un **délai cible de première réponse en heures** (8 heures par défaut) sur le profil de l'entreprise, et jugeons chaque demande ouverte par rapport à ce seul délai
- Voyons le registre en un coup d'oeil sur un **tableau de bord** : demandes ouvertes, demandes répondues, temps moyen de première réponse pour les demandes déjà répondues, et nombre de demandes au-delà du délai
- Lisons la **liste des demandes en retard** sur le même tableau de bord : chaque demande ouverte qui attend depuis plus longtemps que le délai cible, nommée avec son contact, son objet et sa durée d'ouverture
- Composons un **brouillon de relance** pour toute demande ouverte ou répondue, en français, en anglais ou en espagnol, construit à partir du seul registre : le nom du contact, l'objet, le nom de l'entreprise, et soit la durée d'ouverture de la demande, soit la date d'envoi de la première réponse
- **Consignons chaque relance sur la demande** lorsqu'un brouillon est composé, avec sa date et sa langue, pour que le registre montre combien de fois une personne a déjà reçu un message, et quand
- Gardons un **profil d'entreprise** (nom et contact) sur lequel les brouillons s'appuient, pour que chaque relance porte le bon nom et la bonne façon de répondre
- Consignons l'**issue de chaque demande**, avec sa date : est devenu client, parti ailleurs, sans réponse, ou ne correspond pas ; une demande dont l'issue est consignée quitte la liste des ouvertes et la liste des retards, et effacer l'issue la rouvre
- Lisons la **vue Par canal** : chaque canal sur lequel le registre a reçu des demandes, avec son nombre de demandes, combien ont une première réponse, le délai médian de première réponse sur ce canal, et combien sont en retard en ce moment, pour que le canal le plus lent soit un chiffre et non une impression
- Lisons la **vue Par langue** : chaque langue dans laquelle le registre a reçu des demandes, avec son nombre de demandes, combien ont une première réponse, le délai médian de première réponse dans cette langue, et combien sont en retard en ce moment, pour qu'une langue qui attend plus longtemps soit un trou de couverture avec un chiffre, et non une impression
- Lisons la **vue Par objectif de première réponse** : chaque demande relue contre le délai cible enregistré sur le profil de l'entreprise, avec combien de premières réponses sont arrivées dans le délai, combien après, combien de demandes ouvertes l'ont déjà dépassé, combien sont encore dans le délai, combien se sont closes sans première réponse consignée, et la part des premières réponses arrivées dans le délai, pour que tenir la promesse soit un chiffre et non une impression
- Lisons la **vue Par relance** : chaque demande relue selon le nombre de relances qu'elle a réellement reçues, aucune pour le moment, une, deux, ou trois ou plus, avec la part des demandes relancées au moins une fois et combien sont encore ouvertes sans aucune relance, pour que la persistance soit un chiffre et non une intention
- Lisons la **vue Par mois** : chaque demande relue selon le mois civil où elle est arrivée, le mois le plus récent d'abord, avec combien sont arrivées ce mois-là, combien ont une première réponse, le délai médian de première réponse de ce mois, et sa part de toutes les demandes, les demandes sans date utilisable restant à part, pour que la tendance dans le temps soit un chiffre et non un souvenir
- Lisons la **vue Par jour de semaine** : chaque demande relue selon le jour de semaine où elle est arrivée, du lundi au dimanche, avec combien sont arrivées chaque jour, combien ont une première réponse, le délai médian de première réponse de ce jour, et combien sont en retard en ce moment, les demandes sans date utilisable restant à part, pour que le jour qui attend le plus longtemps soit un chiffre et non une impression
- Lisons la **vue Par année** : chaque demande relue selon l'année civile où elle est arrivée, l'année la plus récente d'abord, avec combien sont arrivées cette année-là, combien ont une première réponse, le délai médian de première réponse de cette année, et combien sont en retard en ce moment, les demandes sans date utilisable restant à part, pour qu'une année se lise contre l'année qui la précède depuis le registre lui-même
- Lisons la **vue Issues des demandes** : chaque issue comptée avec sa part des demandes décidées, les demandes toujours ouvertes, la conversion parmi les demandes décidées et parmi toutes les demandes, et le délai moyen jusqu'à l'issue, le tout lu à partir des issues au registre
- Exportons et importons une **sauvegarde JSON** de tout : demandes, issues, relances, profil de l'entreprise et délai cible

## Pour qui nous l'avons construit

Travailleuses et travailleurs autonomes, métiers spécialisés, consultantes et consultants, studios, commerces et petites équipes de service qui reçoivent des demandes par plus d'un canal, y répondent entre d'autres tâches, et travaillent avec des contacts dans plus d'une langue. Surtout les équipes qui savent que des demandes restent sans réponse, sans pouvoir dire lesquelles, combien de temps elles ont attendu, ni si quelqu'un a relancé.

## Les langues, correctement

L'interface porte l'ensemble complet des langues OVIA : un **sélecteur de 76 langues**, l'anglais comme source, les libellés français et espagnols rédigés à la main, et les 73 autres langues passant par le même flux de traduction que le site OVIA. Chaque libellé suit le choix : le tableau de bord, le formulaire, le registre, la rédaction et les réglages. Chaque demande porte aussi **sa propre langue**, consignée au moment de son enregistrement, et les brouillons de relance se composent en français, en anglais ou en espagnol, au choix pour chaque brouillon. La formulation de chacune de ces trois langues est écrite dans cette langue, et non passée par une traduction mot à mot automatique.

## Comment l'avantage se construit

- **Vos données s'accumulent ici.** Chaque demande consignée, chaque première réponse chronométrée et chaque relance enregistrée rendent le registre plus fidèle à la vitesse réelle de réponse de l'entreprise. Cet historique croissant et structuré est un coût de changement qu'aucune boîte de réception vide ne peut égaler.
- **La profondeur des langues est le créneau.** Les outils de réception mondiaux ajoutent souvent les langues comme une mince couche de traduction. Nous avons écrit tout le flux et les brouillons, en français, en anglais et en espagnol dès le départ, et l'interface porte 76 langues.
- **Le minuteur est lié au registre.** L'attente, le délai cible et la réponse siègent sur la même demande, pour que le retard se lise dans le registre lui-même : quelle demande dérive, et de combien, se voit avant que l'attente ne coûte le travail, au lieu d'être reconstruit de mémoire plus tard.
- **La rapidité se lit par canal.** Une moyenne sur tous les canaux cache celui où les demandes attendent. Le registre relit chaque canal pour lui-même, avec l'attente médiane, pour que le canal qui demande du travail soit celui que le registre nomme.
- **La rapidité se lit par langue.** Une moyenne sur toutes les langues cache celle où les demandes attendent quelqu'un qui puisse y répondre. Le registre relit chaque langue pour elle-même, avec l'attente médiane, pour que la langue qui demande une couverture soit celle que le registre nomme.
- **La rapidité se lit contre le délai cible.** Un temps moyen de première réponse ne dit jamais si la promesse a été tenue. Le registre relit chaque demande contre le délai qu'il a enregistré, et donne la part des premières réponses arrivées dans le délai, pour que la promesse se vérifie dans le registre, et non de mémoire.
- **La persistance se relit, elle ne se suppose pas.** La plupart des demandes sont abandonnées après une relance, alors que les guides placent la fourchette utile à trois à cinq avant un message de clôture. Le registre relit chaque demande selon les relances réellement consignées sur elle, pour que les demandes que personne n'a encore relancées soient nommées par le registre lui-même.
- **Le temps se relit, il ne se totalise pas.** Un seul total sur tous les mois aplatit la tendance : un mois chargé cache un mois calme, et un mois où la rapidité a glissé disparaît dans l'année. Le registre relit chaque mois seul, à partir des dates d'arrivée déjà consignées, pour que le mois se compare au mois depuis le registre lui-même.
- **La rapidité se lit par jour de semaine.** Une moyenne sur toute la semaine cache le jour où les demandes attendent : un vendredi soir et un jour de week-end portent une autre attente qu'un mardi matin. Le registre relit chaque jour seul, du lundi au dimanche, avec l'attente médiane, pour que le jour qui a besoin de couverture soit celui que le registre nomme.
- **Les années se relisent, elles ne se totalisent pas.** Un seul total sur toutes les années aplatit le registre : une année chargée cache une année lente, et une année où la rapidité a glissé disparaît dans l'ensemble. Le registre relit chaque année seule, depuis les dates d'arrivée déjà au registre, pour que le bilan annuel compare année contre année, les saisons retirées.
- **Les issues bouclent la boucle.** Un registre qui ne chronomètre que les réponses ne peut pas dire si les réponses ont gagné du travail. Chaque issue consignée transforme le registre en un relevé de conversion : quelles demandes sont devenues des clients, lesquelles sont parties ailleurs, et combien de temps une décision a pris, dans l'historique de la demande elle-même.
- **Les relances restent honnêtes.** Un brouillon construit à partir du seul registre ne peut dire que ce que le registre soutient : qui a écrit, à quel sujet, et depuis combien de temps l'attente dure. Rien n'est inventé pour remplir un modèle.
- **L'outil s'insère dans le travail quotidien.** Consigner, répondre et relancer ne sont pas des tâches ponctuelles ; c'est le rythme quotidien qui fait gagner du travail. Un outil qui siège dans ce rythme reste.
- **Les contacts le voient.** Chaque relance qu'un contact reçoit a été composée depuis un registre qui a chronométré l'attente, et ce soin se voit dans la réponse elle-même.

## Local d'abord et privé

Il n'y a ni compte ni serveur. Tout est stocké uniquement dans le stockage local du navigateur, sur l'appareil où l'outil est utilisé. Rien n'est envoyé nulle part. Exportez une sauvegarde régulièrement, et importez-la sur un autre appareil au besoin.

## Utilisation

Ouvrez l'outil, ajoutez une fois le nom et le contact de l'entreprise, fixez le délai cible de première réponse, et consignez la prochaine demande dès son arrivée. Aucune étape d'inscription ne se met en travers.

## La version gérée : Never Miss a Customer

Le Registre des demandes est la porte d'entrée gratuite de **Never Miss a Customer**, le système OVIA qui veille à ce que chaque demande reçoive une réponse à temps. Le registre, les minuteurs et les brouillons de relance vivent ici, dans le navigateur, sans frais, et les registres restent les vôtres. Lorsque le volume dépasse le temps disponible, le système géré reprend le même rythme : chaque canal surveillé à mesure que les demandes arrivent, chaque première réponse chronométrée par rapport au délai cible, chaque demande en retard signalée avant que l'attente ne devienne un client perdu, et des relances préparées à partir du registre pour chaque demande ouverte. L'outil reste gratuit dans tous les cas ; le service est simplement là lorsque le travail mérite d'être confié.

## Licence

MIT, voir `LICENSE`.
