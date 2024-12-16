Outil principal : Chatgpt

(ce texte a été corrigé par ChatGPT pour d'éventuelles fautes d'orthographe, de syntaxe ou de grammaire. ).

Ma première version du script a été créée en grande partie grâce à chatgpt, c'était du script pur à base de parser.add_argument('--search', '-s', nargs=2, metavar=('field', 'value'), ce qui est un élément assez dur pour moi. Cependant, la deuxième version du script, qui n'intègre plus de gros éléments comme ceux-ci, a été plus codée par moi (sauf pour les parties que j'ai récupérées de la première version et la fonction print_table). Et heureusement que je l'ai codée moi-même, car à plusieurs reprises, j'ai demandé à ChatGPT d'améliorer le fonctionnement et celui-ci réinventait complètement le code. Par exemple, je voulais faire une boucle lors du choix de dossier CSV par l'utilisateur.
Exemple:
![Capture d'écran 2024-12-16 150833](https://github.com/user-attachments/assets/ec42118b-137f-469a-8b0e-130cd459c44c)

Au départ : si l'utilisateur entrait un mauvais nom, le programme s'arrêtait. Je voulais donc demander à ChatGPT de faire une boucle while pour que l'utilisateur soit forcé de sélectionner un dossier. ChatGPT m'a bien fait la boucle while, mais celle-ci arrêtait le programme quand on sortait de la boucle. Je me suis donc résolu à l'écrire moi-même.


***

Les grands cas où j'ai utilisé ChatGPT étaient pour corriger mon code ou pour essayer de gagner du temps d'écriture (je sais écrire des while et des if, mais je gagne beaucoup de temps à le faire écrire par ChatGPT).

J'ai aussi tenté de raccourcir le programme avec ChatGPT, cependant, cela donnait plus de problèmes que de solutions.

Pour les tests unitaires, ceux-ci ont majoritairement été écrits par ChatGPT, comparé au TP09 où c'était assez évident et facile de mettre tout en place et d'écrire le code. J'ai trouvé ça plus dur avec ce script.

***

Concernant mes prompts, j'ai essayé plusieurs styles, des prompts courts et précis, par exemple "créer une fonction pour un affichage en tableau" => prompt écrit lorsque l'affichage était très basique.

Et d'autres prompts plus longs avec beaucoup de détails : "pour la génération de rapport, il faut que le contenu du rapport soit ce que l'utilisateur a choisi (le triage effectué). Par exemple, si l'utilisateur ne cherche que les casques, le contenu du rapport ne doit être que les lignes avec comme nom : 'casque'" => prompt écrit lorsque les rapports contenaient tous la même chose peu importe le triage.

Le plus gros problème que j'ai eu avec ChatGPT fut lors de ma première version ou pendant l'écriture des tests unitaires. Une erreur apparaissait en boucle, peu importe ce que j'essayais. Je n'ai pas su la régler même avec l'aide de ChatGPT, Copilot, Claude.ia et Gemini. À cette heure, je ne sais toujours pas pourquoi ça ne fonctionnait pas.

***

En conclusion, l'utilisation de ChatGPT m'a grandement aidé, que ce soit dans la compréhension du code jusqu'à la création pure et simple de code par celui-ci. Certaines limites de l'IA ont été remarquées, comme l'écriture de code complexe ou encore la compréhension des prompts (sur ce point, je prends aussi la responsabilité de prompts parfois peu clairs). La plus grosse limitation fut lors de troubleshooting avec les tests unitaires où j'avais des erreurs en boucle que je ne comprenais pas et apparemment lui non plus.