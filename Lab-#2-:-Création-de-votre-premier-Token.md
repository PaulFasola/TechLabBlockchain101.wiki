[Cliquez-ici]() pour accéder au projet incomplet   
[Cliquez-ici]() pour accéder au projet terminé

### **Rappels sur la notion de "Token"**

**Un token n'est pas un coin**
Si jamais vous ne m'avez pas entendu insister la dessus pendant la partie théorique, c'est le moment de bien lire !   
   

Un coin est un moyen de paiement
La plupart des coins sont basés sur des blockchains elles même basées directement de celle du Bitcoin (par fork)

Un token n'est pas forcément un moyen de paiement, celui-ci peut avoir un champ d'utilisation beaucoup plus vaste.
Un token est en réalité "porté" par une blockchain qui dispose de son coin représentatif (même si ce n'est pas toujours vrai). La blockchain la plus connue supportant le concept de tokens est celle de l'Ethereum.
Concevoir un token est donc trivial : il n'y a pas besoin de forker quoique ce soit ou de créer une nouvelle blockchain.
Les tokens sont distribués grâce a des événements comme des ICOs ([Initial Coin Offering](https://fr.wikipedia.org/wiki/Initial_coin_offering)).    
Pour en générer, il suffit d'y migrer un contrat définissant le jeton et son interface. Par soucis de normalisation, certaines ERC/EIP (pour Ethereum Request for Comments / Ethereum Improvement Proposal) sont adoptées massivemnt (comme l'ERC21). C'est cette ERC/EIP qu'on utilisera ;)
  

## Étape 1 :
  
 
## Étape 2 : 
 

## Étape 3 : Tester c'est (douter?) obligé ! 
Beaucoup n'aiment pas ça, et pourtant il est incontournable de tester son code. Encore plus quand on manipule des valeurs qui peuvent être financières ! Vous n'aimeriez pas transférer 10 000 de vos tokens au lieu d'un seul à votre destinataire, si?

  

## Étape 4 : Déploiement sur la Blockchain ETH locale

  
  

## Étape 5 (bonus) : Manipuler son porte feuille à tokens
J'ai pensé à vous.   
Pour vous éviter une saisie de commande du coté de truffle develop, j'ai exploité la commande "truffle exec" permettant d'exécuter des scripts complets pour vous proposer une interface console (CLI) exposant trois commandes :
- Check Balance (affiche la balance de chacun des comptes)
- Transfer from the owner accout to the next one (transfert le montant désiré du compte détenteur - à l'initial - de tous les tokens (0) vers le compte suivant (1))
- Transfer from an account to another : pareil qu'au dessus, mais vous avez le choix du compte qui sera débité.

Si votre contrat est valide, cet outil devrait fonctionner sans soucis ;)


## Fin du lab
Ceci conclut ce second lab.
Vous avez crée votre premier token !

Maintenant que vous savez générer et manipuler des tokens, il est temps de passer à l'étape supérieure ;)
[direction le Lab numéro 3](/PaulFasola/TechLabBlockchain101/wiki/Lab-%233-:-la-Crypto-Roulette) 