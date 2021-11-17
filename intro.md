### Introducción
[//]: # (este apartado igual hay que cambiarlo cuando desarrollemos los otros apartados)
[//]: # (planteamiento del problema, proposito, metodologia, resulados o hallazgos, conlusion)

Esta es la documentación que recopila el proceso de realización de el proyecto **Konekta4FX**.
Decidimos tomar como tema para nuestro proyecto ampliar y mejorar el juego de conecta4 que desarrollamos para el proyecto final de la asignatura de Programación Modular Orientada a Objetos (PMOO) de 1º curso.

El juego conecta4 consiste en un tablero sobre el que dos jugadores ponen sus fichas con el objetivo de conectar 4 del mismo color entre sí en una línea recta. Por lo tanto hay 3 opciones: en horizontal, en vertical y en diagonal.

Lo especial de nuestra versión es que implementamos un cambio substancial al juego base, se trata de la introducción de comodines. Diseñamos dos tipos de comodines: bomba y transformar.
El primero hace desaparecer las fichas contiguas (independientemente si son suyas o del rival), por lo tanto, si las hubiera, las fichas de los lados y la inferior.

Zenbait aldaketa dakartza gure bertsio honek, izan ere komodinak erabiliko ditugu. Komodinak abantailak emango dituzte partidan, eta hurrengokoak izango dira:
* Bonba: Albokoak ezabatuko dira, berdin da zein motatakoak diren.
* Eraldatu: Azpiko fitxa bat zure koloreko fitxa bihurtuko da.

Komodinak aktibatu beharko dira eta aktibatu eta gero botatzen den hurrengo fitxak aktibatutako boterearen propietateak izango ditu.

Komodinak taulan ausazko posizioetan agertuko dira. Hauek eskuratuko dira fitxa bat komodin bat dagoen posizioan erortzen denean (adibidez: komodinetako bat 3. errenkadan eta 2. zutabean badago eta 2. errenkadan eta 2. zutabean aurkariak fitxa jarri badu, zuk komodina eskuratzeko ahalmena izango duzu zure aukariaren gainean fitxa jarriz). 

* OHARRA: komodinak lortu aurretik jokalariak ez du jakingo zein den egokituko litzaiokeen komodina.

Komodin bat jada izatekotan eta zure fitxa bat komodindun gelaxka batean erortzekotan komodin zaharra ezabatu eta berriarekin geratuko zara.
