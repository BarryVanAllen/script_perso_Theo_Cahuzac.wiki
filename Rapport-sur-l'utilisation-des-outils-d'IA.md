Outils principales : Chatgpt et claude.ia

Ma première version du script à été crée partie car c'était principalement du script pur à base de "parser.add_argument('--search', '-s', nargs=2, metavar=('field', 'value')" ce qui sont des éléments assez dur pour moi. Cependant la deuxième version du script qui n'intègre plus de gros élément comme ceux ci-dessus à été plus codé par moi (sauf pour les parties que j'ai récupéré de la première version et la fonction print_table). Et heureusement que je l'ai codé moi même car à plusieur reprise j'ai demandé a chatgpt d'amélioré le fonctionnement et celui-ci réinventais complètement le code. Par exemple je voulais faire une boucle pour que lors du choix de dossier csv par l'utilisateur : 
![Capture d'écran 2024-12-16 150833](https://github.com/user-attachments/assets/4437ab88-2452-48cb-84f8-f5ee62c729ad)

Si l'utilisateur entrait un mauvais nom le programme s'arrettait. je voulais donc demandé à chatgpt de faire une boucle while pour que l'utilisateur soit forcer de sélectionner un dossier. Chatgpt m'as bien fait la boucle while mais celle ci arrettait le programme quand on sortait de la boucle.
Je me suis donc résolu a l'écrire moi même.

Les grands cas ou j'ai utilisé chatgpt était pour corrigé mon code ou pour essayer de gagner du temps d'écriture (je sais écrire des while et des if mais je gagne beaucoup de temps à le faire écrire par chatgpt).

J'ai aussi tenté de raccourcir le programme avec chatgpt cependant ça donnais plus de problème que de solutions.