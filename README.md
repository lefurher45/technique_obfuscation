PE Encryptor & Stealth Loader
Cet outil est un framework permettant de chiffrer et d'embarquer des exécutables Windows (PE - Portable Executable) dans un conteneur C++ conçu pour une exécution furtive en arrière-plan.
Mécanisme de fonctionnement
Le processus se déroule en plusieurs étapes pour assurer la protection et la discrétion de l'exécutable embarqué :
1.	Modification du Subsystem : Le script modifie l'en-tête PE de l'exécutable cible pour passer du sous-système console (IMAGE_SUBSYSTEM_WINDOWS_CUI) au sous-système GUI (IMAGE_SUBSYSTEM_WINDOWS_GUI). Cela empêche Windows de créer automatiquement une console lors de l'exécution.
2.	Chiffrement Multi-XOR : L'exécutable est soumis à plusieurs passes de chiffrement XOR avec des clés aléatoires. Cela rend le contenu statique du fichier méconnaissable pour les systèmes de détection basés sur les signatures.
3.	Chunking et Polymorphisme : Le fichier chiffré est divisé en petits blocs (chunks) qui sont renommés aléatoirement. L'ordre de ces blocs est mélangé (shuffle) lors de la reconstruction en mémoire. Des noms de variables aléatoires sont générés à chaque exécution pour polymorphiser le code C++ généré.
4.	Chargeur C++ furtif : Le code C++ généré intègre des techniques avancées pour garantir une exécution sans fenêtre :
o	Suppression immédiate de la console : Utilisation de FreeConsole() et de redirections vers NUL.
o	Techniques de masquage : Utilisation de ShowWindow, DestroyWindow et des flags de création de processus (CREATE_NO_WINDOW) pour empêcher l'affichage de toute interface.
o	Chargement en mémoire (Reflective Loading) : Le chargeur déchiffre les blocs, les réassemble, résout les dépendances (imports), gère les relocalisations (Base Relocations) et ajuste les permissions mémoire (VirtualProtect) avant de transférer le contrôle au point d'entrée (Entry Point) de l'exécutable original en utilisant le contexte de thread (GetThreadContext/SetThreadContext).
Utilisation
Prérequis
·	Python 3.x
·	pefile (pip install pefile)
·	Compilateur C++ (ex: g++ via MinGW)
Génération
Le script génère un fichier C++ à partir d'un exécutable PE source :
python encrypt_pe.py <fichier_PE_cible> <fichier_sortie.cpp>

Compilation (Exemple avec g++)
Pour obtenir une exécution totalement invisible, utilisez les flags suivants :
g++ -o programme_furtif.exe <fichier_sortie.cpp> -static -mwindows -s -Wl,-subsystem,windows

Avertissement
Cet outil est fourni à des fins éducatives et de recherche en cybersécurité uniquement. L'utilisation de ces techniques sur des systèmes sans autorisation explicite est illégale.
