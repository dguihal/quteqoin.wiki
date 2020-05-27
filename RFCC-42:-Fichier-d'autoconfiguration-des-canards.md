CoinCoin Working Group
Request for CoinCoin: 42
Category: Moulage

Fichier d'autoconfiguration des canards

[TODO]

type de backend:

1: tags not encoded
2: tags encoded_s_
3: without pants
4: autres, olo< :o

	<boardconfig name="olo breizh olivierl">
	  <http>
	    <!-- absolu-->
	    <urlBackend type="1" >http://plop.olivierl.org/board/remote.xml</urlBackend>
	    <urlAdd>http://plop.olivierl.org/board/add.php</urlAdd>
	    <postDataFormat>message=%s</postDataFormat>
	    <!-- a deplacer ??? -->
	    <updateFrequency>42</updateFrequency>
	    <!-- -->
	    <cookies>
	      <cookieName>unique_id</cookieName>
	      <cookieName>md5</cookieName>
	    </cookies>
	  </http>
	  <pinnipede>
	  	<!-- by olo -->
	  	<bgColor>ffddb5</bgColor>
	  </pinnipede>
	  <palmipede>
	    <msgMaxLength>500</msgMaxLength>
	  </palmipede>
	</boardconfig>

DTD

TODO: a faire :o

Systeme pour obtenir les cookies: (?)

Olo:
20:00:02 pour les cookies, moi je rajouterais une url genre
blabla/getCookies.php avec en contenu post "user=truc&password=machin"
et qui retourne la chaîne à mettre dans le fichier de conf pour les cookies, comme
ça le truc qui gèrera le système de conf pourra les demander interactivement




(((Ajouter encore un'autre attribut a <board/>...
getCookies="url_pour_obtenir_les_cookies"
(je sais, le nom de l'attribut suxe).
En fournissant le UserName+Password (encore a def.
le comment), le CoinCoin reçoit en réponse
les paires Nom_du_Cookie, Contenu (sous une forme
encore a déterminer) si le mot de passe est correct.)))
