# User Stories pour la page "Connexion"

## L'utilisateur veut continuer une conversation avec un de ses contacts
**Étant donné** que je suis un utilisateur qui possède des contacts dans ma liste à gauche de l'écran,

**Lorsque** je clique sur un de ces utilisateurs 

**Alors** le système affiche l'historique des conversations avec ce dernier dans la fenêtre de droite

## L'utilisateur envoyer un message à un de ses contacts
**Étant donné** que je suis un utilisateur qui suit sur une conversation avec un de mes contacts,

**Lorsque** j'écris un message dans le champ "message" en bas de la conversation et que je clique sur l'envoi

**Alors** le système envoi le message à l'utilisateur et le message s'ajoute à l'historique de conversation

## L'utilisateur veut supprimer une conversation
**Étant donné** que je suis un utilisateur qui possède des contacts dans ma liste à gauche de l'écran,

**Lorsque** je clique sur un la corbeille à droite du nom d'un de mes contacts

**Alors** le système supprime l'historique de conversation et ce contact dans la liste

## L'utilisateur veut accéder à l'ajout de contact
**Étant donné** que je suis un utilisateur qui se situe sur la page chat,

**Lorsque** je clique sur "Nouvelle conversation" en bas de la fenêtre à gauche de l'écran

**Alors** le système change la fenêtre de gauche en faisant apparaitre un formulaire avec un champ de recherche de contact, un champ message et un bouton d'envoi

## L'utilisateur veut ajouter un contact
**Étant donné** que je suis un utilisateur qui a cliqué sur "Nouvelle conversation",

**Lorsque** je remplie les champs correctement et que je clique sur "Envoyer",

**Alors** le système envoie le message et une nouvelle conversation est crée. Je peut voir de nouveau ma liste de contacts avec en addition celui que je viens d'ajouter