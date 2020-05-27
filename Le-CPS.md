Le CPS, Coincoin Positionning System, est un moyen de récupérer les coodonnées d'une moule depuis son user-agent (modifiable dans les coincoins) si elle a pris la peine de le modifier en conséquence.

Pour faire simple, le cps se définie dans le useragent de la façon suivante:

cps:lat:lon

où lat et lon sont respectivement la latitude et la longitudes en décimales signées. Ainsi cps:45.00:-25.45 correspond à 45° Nord et 25.45° Ouest.

Il est important de noter deux choses:

    Le cps se doit d'être à la fin du User-Agent,
    si l'User-Agent est trop long, il sera tronqué.

