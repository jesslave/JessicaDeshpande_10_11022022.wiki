# User Stories pour la page "Connexion"

## L'utilisateur veut afficher le formulaire de création de compte sur la plateforme
**Étant donné** que je suis un utilisateur qui n'a pas de compte et que je suis sur la page de connexion,

**Lorsque** je clique sur "créer un compte" 

**Alors** le système affiche un nouveau formulaire de création avec les champs nom prénom email à remplir ainsi qu'une checkbox indiquant si oui ou non je suis un tuteur. Il y a en bas de page un bouton "S'inscrire".

## Un élève veut créer un compte sur la plateforme

**Étant donné** que je suis un élève sur le formulaire de création de compte

**Lorsque** je remplie les champs correctement,

**Alors** le système m'indique que mon inscription a bien été prise en compte et je reçois un mail de confirmation.

## Un bénévole veut créer un compte sur la plateforme
**Étant donné** que je suis un bénévole sur le formulaire de création de compte

**Lorsque** je remplie les champs correctement et que je coche la case "Je suis un tuteur",

**Alors** le système m'indique que mon inscription a bien été prise en compte et je reçois un mail de confirmation.

## Un utilisateur veut se connecter à la plateforme
**Étant donné** que je suis un utilisateur sur la page de connexion et que je possède un compte

**Lorsque** je remplie mes logins correctement,

**Alors** le système m'envoie sur la principale de l'application.

## Un utilisateur a oublié et veut réinitialiser son mot de passe
**Étant donné** que je suis un utilisateur sur la page de connexion et que je possède un compte

**Lorsque** je clique sur "mot de passe oublié",

**Alors** le système me redirige vers un formulaire avec un champ adresse email et un bouton "Envoyer".

## Un utilisateur réinitialise son mot de passe
**Étant donné** que je suis un utilisateur sur le formulaire d'envoi de lien de réinitialisation de mot de passe

**Lorsque** je remplie le champ email avec mon adresse et que je clique sur envoyer,

**Alors** le système m'envoie à l'adresse donnée un lien de réinitialisation de mot de passe.

## Un utilisateur reçois un mail de réinitialisation de mot de passe
**Étant donné** que je suis un utilisateur sur ma boite mail après cliqué sur "mot de passe oublié"

**Lorsque** je clique sur le mail reçu et le lien de réinitialisation,

**Alors** je suis redirigé vers une page pour changer mon mot de passe.

## Un utilisateur change son mot de passe
**Étant donné** que je suis un utilisateur sur la page pour changer son mot de passe

**Lorsque** lors que je remplie le champ mot de passe, et confirmation du mot de passe correctement,

**Alors** le système modifie bien mon mot de passe.