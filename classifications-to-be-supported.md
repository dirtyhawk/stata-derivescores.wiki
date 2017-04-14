* ISCO68
* ISCO88 (ILO, [COM](http://ec.europa.eu/eurostat/ramon/nomenclatures/index.cfm?TargetUrl=LST_CLS_DLD&StrNom=ISCO_88_CO&StrLanguageCode=EN&StrLayoutCode=HIERARCHIC), Ganzeboom)
* ISCO08
* KldB88
* KldB92, [destatis/Klassifikationsserver](https://www.klassifikationsserver.de/klassService/index.jsp?variant=kldb1992)
* KldB2010, [arbeitsagentur.de/KldB2010](https://statistik.arbeitsagentur.de/Navigation/Statistik/Grundlagen/Klassifikation-der-Berufe/KldB2010/KldB2010-Nav.html)
* DKZ
* WZ2003 (two digits)
* WZ2008 (two digits)
* Nace Rev 1 (two digits)
* Nace Rev 1.1 (two digits)
* Nace Rev 2 (two digits)

TODO: document sources

Possible data structure for documentations:

| scheme_id | value | label |
| --- | --- | --- |
| KldB2010 | 12345 | Berufblub |
| KldB2010 | 12346 | Berufbla |
| EGP | 1 | Klasse I |
| EGP | 2 | Klasse II |

Possible data structure for crosswalk operations:

| input_scheme_id | input_value | output_schme_id | output_value | prob |
| --- | --- | --- | --- | --- |
| KldB2010 | 12345 | EGP | 1 | 1 |
| KldB2010 | 12346 | EGP | 1 | 0,5 |
| KldB2010 | 12346 | EGP | 2 | 0,5 |
