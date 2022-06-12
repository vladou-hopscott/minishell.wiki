## cd

    ash-5.1$ help cd
    cd: cd [-L|[-P [-e]] [-@]] [rép]
    Change le répertoire de travail du shell.
    
    Change le répertoire actuel vers DIR.  Le répertoire DIR par défaut
    est donné par la variable « HOME » du shell.
    
    La variable CDPATH définit le chemin de recherche du répertoire contenant
    DIR. Les noms de répertoires alternatifs dans CDPATH sont séparés par un deux-point « : ».
    Un nom de répertoire vide est identique au répertoire actuel.  Si DIR commence
    avec une barre oblique « / », alors CDPATH n'est pas utilisé.
    
    Si le répertoire n'est pas trouvé et que l'option « cdable_vars » du shell est définie,
    alors le mot est supposé être un nom de variable. Si la variable possède une valeur,
    alors cette valeur est utilisée pour DIR.
    
    Options :
      -L	force le suivi des liens symboliques : résout les liens symboliques dans
    		DIR après le traitement des instances de « .. »
      -P	utilise la structure physique des répertoires sans suivre les liens
    		symboliques : résout les liens symboliques dans DIR avant le traitement des
    		instances de « .. »
      -e	si l'option -P est fournie et que le répertoire de travail actuel ne peut pas
    		être déterminé avec succès, alors sort avec un code de retour non nul
      -@  sur les systèmes qui le supporte, présente un fichier avec des attributs
    		étendus comme un répertoire contenant les attributs du fichier
    
    Le comportement par défaut est de suivre les liens symboliques, comme si « -L » était précisé.
    « .. » est traité en retirant le composant immédiatement avant dans le chemin jusqu'à
    la barre oblique ou le début de DIR.
    
    Code de sortie :
    Renvoie 0 si le répertoire est changé et si $PWD est correctement défini
    quand -P est utilisé ; sinon autre chose que 0.
