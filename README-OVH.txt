PNEU IMPORTE — SITE STATIQUE
============================

CONTENU
- index.html : accueil
- association.html : présentation de l'association et feuille de route
- activites.html : activités
- soutenir.html : adhésion, dons, bénévolat et relais
- contact.html : contact par e-mail
- mentions-legales.html : modèle à compléter
- assets/ : CSS, JavaScript, favicon et logos/illustrations Pneu Importe
- robots.txt et sitemap.xml

AVANT PUBLICATION — À FAIRE
1. Dans contact.html, remplacer CONTACT@PNEUIMPORTE.FR par l'adresse e-mail réelle de l'association (dans le href et le texte).
2. Remplacer le lien Instagram générique par l'URL du compte Pneu Importe.
3. Dans mentions-legales.html, compléter l'adresse du siège, le RNA, le nom/fonction du directeur de publication et l'e-mail.
4. Vérifier les informations de l'hébergeur et les mentions légales selon votre situation.
5. Les logos fournis sont intégrés dans l'en-tête, le pied de page et la page Association. La mascotte est intégrée à l'accueil. Vous pouvez ajouter vos photos dans assets/img.

DÉPLOIEMENT OVH MUTUALISÉ
1. Décompresser le ZIP sur votre ordinateur.
2. Dans l'espace client OVHcloud > Web Cloud > Hébergements > votre hébergement > Multisite, vérifier que pneuimporte.fr est associé au bon dossier racine.
3. Se connecter en SFTP avec FileZilla (hôte, identifiant, mot de passe et port fournis par OVH).
4. Envoyer le CONTENU du dossier pneuimporte-site dans le dossier racine associé au domaine (souvent www, mais vérifiez le chemin exact dans Multisite).
   Important : index.html doit se trouver directement dans le dossier racine, pas dans un sous-dossier pneuimporte-site.
5. Activer le certificat SSL dans l'espace OVH, puis tester https://pneuimporte.fr et https://www.pneuimporte.fr.
6. Si vous utilisez www, configurer une redirection cohérente vers le domaine principal depuis OVH ou via les réglages adaptés.

TEST LOCAL
Ouvrir index.html dans un navigateur. Pour un aperçu plus fidèle, lancer un serveur local depuis ce dossier :
  python -m http.server 8000
Puis ouvrir http://localhost:8000.

AUCUN BUILD N'EST NÉCESSAIRE.
Le site utilise uniquement HTML, CSS et JavaScript natifs.
