# Générateur de Texte

## Description

Un projet Python pour générer du texte automatiquement à partir de différentes sources et modèles.

## Caractéristiques

- Génération de texte basée sur des modèles prétraînés
- Support de plusieurs langues
- Interface simple et intuitive
- Personnalisation des paramètres de génération

## Prérequis

- Python 3.7 ou supérieur
- pip (gestionnaire de paquets Python)

## Installation

1. Clonez le dépôt :
```bash
git clone https://github.com/Manos2605/text_generator.git
cd text_generator
```

2. Installez les dépendances :
```bash
pip install -r requirements.txt
```

## Utilisation

```python
from text_generator import TextGenerator

# Créer une instance du générateur
generator = TextGenerator()

# Générer du texte
text = generator.generate(prompt="Bonjour", max_length=100)
print(text)
```

## Contribution

Les contributions sont les bienvenues ! Pour contribuer :

1. Forkez le dépôt
2. Créez une branche pour votre fonctionnalité (`git checkout -b feature/AmazingFeature`)
3. Committez vos changements (`git commit -m 'Add some AmazingFeature'`)
4. Poussez vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrez une Pull Request

## Licence

Ce projet est sous licence MIT. Consultez le fichier LICENSE pour plus de détails.

## Auteur

**Manos2605**

## Support

Pour toute question ou problème, veuillez ouvrir une issue sur le dépôt.
