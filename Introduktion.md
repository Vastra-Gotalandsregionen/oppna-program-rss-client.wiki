



# Introduktion 

RSS-portleten anv?nds f?r att visa RSS-fl?den i en portal. Vilka fl?den som ska visas konfigureras i portletens inst?llningar. Det finns ?ven m?jlighet att konfigurera hur m?nga nyheter som ska visas (dock max 20 st oavsett inst?llning).

Nyheterna visas i en elegant design och det finns m?jlighet att expandera/minimera diverse texter samt sortera p? datum och titel.

# Teknik 

Portleten ?r utformad enligt [JSR 286](http://jcp.org/en/jsr/detail?id=286 ) med hj?lp av Spring Portlet MVC. Integrationen mot notes sker via en RESTfull webservice som anropas mha Springs [RestTemplate](http://static.springsource.org/spring/docs/3.0.x/javadoc-api/org/springframework/web/client/RestTemplate.html ).

F?r parsning av RSS-fl?dets XML och konvertering till objektmodell anv?nds [://rome.dev.java.net/ Rome](https).

I vylagret anv?nds javascriptbiblioteket [jQuery](http://jquery.com ) f?r grafiska effekter och underl?ttande av AJAX-hantering.