# CoinCoin autodiscover


`GET /?describe (olo< compliant :o) ou /?discover (?) avec HTTP/1.{0,1}`

ou

`GET /describe.{xmdr,sdp}` (fichier statique...)

en réponse:

`content-type: application/x-moulediscover+xml`

Ex.:

	<map>
	  <services name="coincoin" [base="url_absolue|url_relative"] [comment=""]>
	    <!-- un simpe controle sur le mime type permet au UA de selectionner les services qu'il peut exploiter...-->
	    <link type="application/rss+xml" [comment=""]>url_relative|url_absolue</link>
	    <link type="application/x-boardconfig+xml" [comment="cf rfcc42"]>url_relative|url_absolue</link>
	    <link type="image/png" [comment="image du jour"]>url_relative|url_absolue</link>
	    <!-- pourquoi pas? -->
	    <link type="application/x-moulediscover+xml" [comment="plop"]>url_relative|url_absolue</link>
	  </services>
	  <!-- pour une jolie tribune ring :o-->
	  <ring>`
	    <!-- url_absolue : http://foo.coincoin.org/?describe , http://plop.coincoin.org/autodiscover/describe.sdp, etc...-->
	    <!-- si le ring est bien fait, on peut recuperer toutes les tribunes sur le net :o -->
	    <link type="application/x-moulediscover+xml" [comment=""]>url_absolue</link>
	    <link type="application/x-moulediscover+xml" [comment=""]>url_absolue</link>
	  </ring>
	</map>

ou

`
content-type: application/sdp
`

## Url relative

1. Si base n'est pas specifié : /+link_url_relative
2. Si base est specifié

  * Base est une url relative: /+base_url_relative+/+link_url_relative
  * Base est une url absolue: base_url_absolue+/+link_url_relative

  
## Les `<services />`
